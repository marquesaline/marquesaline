---
layout: post
lang: pt
page_id: post-n-plus-1-rails
title: "N+1 queries no Rails: o que é, como identificar e como corrigir"
description: "Entenda o que é o problema de N+1 queries, como encontrar com logs, Bullet e Sentry, e quando usar preload, eager_load, includes ou joins no Rails."
permalink: "/n-plus-1-rails"
date: 2026-12-27
categories: ["Ruby on Rails", "Engenharia de Software"]
---

Se você já trabalhou ou estudou usando algum ORM, como o [Active Record](/padrao-active-record), é bem provável que já tenha ouvido falar de N+1 queries. E mesmo sendo um problema conhecido, vira e mexe ele aparece de novo.

Por isso, hoje a gente vai entender o que ele é, como encontrar esse problema numa aplicação Rails e como corrigir, passando pelas diferenças entre `preload`, `eager_load`, `includes` e `joins`.

Pra começar, vamos imaginar uma plataforma de cursos com uma página bem simples, que lista os cursos e o nome do instrutor de cada um:

```ruby
courses = Course.limit(10)

courses.each do |course|
  puts "#{course.title}, com #{course.instructor.name}"
end
```

O código é curto, o resultado está certo e os testes passam. Só que ele pode fazer 11 consultas ao banco pra mostrar 10 cursos. Se a página passar a mostrar 100, são 101. Se tiver 1000... você já entendeu.

Isso é o N+1. Como nada quebra e a página funciona, o problema pode passar despercebido até a quantidade de dados ou de acessos começar a crescer.

## O que é o problema de N+1 queries?

O nome descreve a conta. É **1** consulta pra buscar a lista principal e mais **N** consultas adicionais, uma pra cada item da lista, quando o código acessa uma associação.

Voltando pra página de cursos, o **1** é a consulta que busca os 10 cursos. Só que ela não traz o nome dos instrutores, então, a cada curso que o loop percorre, a aplicação volta ao banco pra perguntar quem é o instrutor daquele curso.

São 10 cursos, então são 10 perguntas, e esse é o **N**. Somando com a primeira consulta, chegamos nas 11.

Essa conta considera que cada curso tem um instrutor diferente. Se alguns tiverem o mesmo, o Rails pode reaproveitar o resultado pelo [query cache](/cache-rails) e ir menos vezes ao banco, mas cada instrutor novo continua custando uma consulta.

Os models por trás desse exemplo são estes:

```ruby
class Course < ApplicationRecord
  belongs_to :instructor
  has_many :lessons
end

class Instructor < ApplicationRecord
  has_many :courses
end
```

Com três cursos, o SQL gerado fica assim (simplifiquei as consultas do post pra facilitar a leitura):

```sql
SELECT * FROM courses LIMIT 3;
SELECT * FROM instructors WHERE id = 10 LIMIT 1;
SELECT * FROM instructors WHERE id = 11 LIMIT 1;
SELECT * FROM instructors WHERE id = 12 LIMIT 1;
```

A primeira consulta traz os cursos, mas só com o `instructor_id` de cada um. O nome está em outra tabela.

Quando o loop chama `course.instructor`, o Active Record percebe que ainda não tem aquele objeto e vai ao banco buscar. Isso se chama _lazy loading_, ou carregamento preguiçoso, porque a associação só é carregada quando alguém pede.

Só pra deixar claro, o _lazy loading_ não é um erro. Se a gente vai mostrar um único curso, faz todo sentido buscar o instrutor só quando precisar.

Ele vira um problema dentro de um loop, porque o Active Record busca um instrutor por vez, conforme o código vai pedindo. Ele não sabe que, logo em seguida, a gente vai pedir o instrutor do próximo curso, e do próximo, e do próximo...

Aí você pode estar se perguntando se isso só acontece no Active Record.

A resposta é não. O N+1 é um problema geral de acesso a dados, e pode aparecer sempre que o código busca uma lista e depois busca os dados relacionados de cada item, um por um.

O ORM do Django, por exemplo, também carrega relações sob demanda e oferece `select_related` e `prefetch_related` pra evitar isso. Dá até pra criar um N+1 escrevendo SQL na mão, basta colocar a consulta dentro do loop.

O que o ORM faz é deixar o problema menos visível. `course.instructor` parece um acesso a um atributo qualquer, mas pode esconder uma ida ao banco.

## Por que o N+1 é um problema?

Já que essa ida ao banco fica escondida, o N+1 pode passar um bom tempo sem incomodar ninguém. O resultado da página está certo, e o que ele afeta é a performance.

E no começo, talvez nem isso. Com cinco cursos cadastrados, são 6 consultas pequenas, e o resultado aparece rápido do mesmo jeito. O problema aparece quando a quantidade de dados começa a crescer, porque o número de consultas cresce junto. E é aí que vamos começar a ver os problemas com performance.

Pra entender o peso disso, imagina que cada ida e volta entre a aplicação e o banco leve 10 ms. Esse tempo de espera é a **latência**. O valor é fictício, mas olha o que acontece conforme a plataforma ganha cursos, cada um com um instrutor diferente:

| Cursos na página | Consultas com N+1 | Tempo só de espera |
| --- | --- | --- |
| 5 | 6 | 60 ms |
| 100 | 101 | cerca de 1 segundo |
| 1000 | 1001 | cerca de 10 segundos |

Percebe que o código não mudou em nenhuma das três linhas? E cada consulta, sozinha, continua sendo rápida. O que pesa é que uma só começa quando a outra termina, então esses 10 ms vão se somando.

Agora, se a gente buscasse todos os instrutores de uma vez, seriam só 2 consultas, tanto pra 5 quanto pra 1000 cursos. Considerando apenas as duas idas e voltas do exemplo, a espera ficaria perto de 20 ms. É isso que a gente vai fazer na hora de corrigir.

Enquanto a gente não corrige, quem sente primeiro é a pessoa que está ali esperando o resultado aparecer. Só que o banco sente também, já que precisa responder consulta por consulta e fica com a conexão ocupada esse tempo todo.

E isso é com uma pessoa só. Se muita gente abre a mesma página ao mesmo tempo, começa a faltar conexão livre, outras requisições entram na fila, e a gente acaba pagando por mais infraestrutura pra fazer o mesmo trabalho.

No fim, quem usa a aplicação também começa a perceber, porque o tempo de resposta aumenta mesmo sem existir uma consulta isoladamente lenta.

Então todo N+1 é urgente? Não, vai depender do contexto. Se é uma tela interna que sempre lista cinco itens, talvez ninguém nunca note. Mas se é uma página com muito acesso e uma lista que só cresce, uma hora ele aparece.

## Como identificar N+1 queries

### Olhando os logs

Uma forma de encontrar o N+1 é procurar no log da sua aplicação por coisas parecidas com essa:

```text
Course Load (0.4ms)  SELECT * FROM courses LIMIT 3
Instructor Load (0.2ms)  SELECT * FROM instructors WHERE id = 10 LIMIT 1
Instructor Load (0.2ms)  SELECT * FROM instructors WHERE id = 11 LIMIT 1
Instructor Load (0.2ms)  SELECT * FROM instructors WHERE id = 12 LIMIT 1
```

É uma consulta que busca a lista e, logo depois, várias consultas iguais em que só o ID muda. É o mesmo padrão que a gente viu lá no começo.

Com uma associação `has_many`, muda um pouco. Se a página mostrasse as aulas de cada curso, o que se repete seria a busca pelo `course_id`:

```text
Course Load (0.4ms)  SELECT * FROM courses LIMIT 3
Lesson Load (0.3ms)  SELECT * FROM lessons WHERE course_id = 1
Lesson Load (0.3ms)  SELECT * FROM lessons WHERE course_id = 2
Lesson Load (0.3ms)  SELECT * FROM lessons WHERE course_id = 3
```

A tabela e a coluna mudam, mas o desenho é sempre o mesmo. Repara que nenhuma dessas consultas é lenta, então o sinal está na repetição, e não no tempo de cada uma.

Só toma cuidado com uma coisa. Se tiver um registro só, vai aparecer uma consulta de curso e uma de instrutor, e nada vai parecer estranho. O N+1 só fica visível com vários registros, quando a quantidade de consultas cresce junto com a lista.

### Procurando onde a associação é acessada

Nem sempre a consulta extra está no controller. Muitas vezes ele só faz um `Course.limit(10)`, e quem acessa a associação é outro lugar que recebe esses cursos.

Numa **view**, por exemplo, basta um loop como esse:

```erb
<% @courses.each do |course| %>
  <p><%= course.instructor.name %></p>
<% end %>
```

Aqui o loop ainda está visível. Num **serializer**, que monta o JSON de uma API, já fica mais difícil de perceber. Esse exemplo usa a gem `active_model_serializers`:

```ruby
class CourseSerializer < ActiveModel::Serializer
  attributes :id, :title, :instructor_name

  def instructor_name
    object.instructor.name
  end
end
```

Olhando só pra essa classe, não tem nada de errado. Ela cuida de um curso e busca o instrutor dele. Só que, quando o controller faz `render json: Course.limit(10)`, o serializer roda uma vez pra cada curso, e cada um faz a própria consulta. O loop existe, mas está dentro da gem.

Com **GraphQL**, fica mais escondido ainda. Os _resolvers_ são a parte do código que busca o valor de cada campo. Com a gem `graphql-ruby`, o tipo do curso poderia ser assim:

```ruby
class CourseType < Types::BaseObject
  field :title, String, null: false
  field :instructor, InstructorType, null: false
end
```

Não tem nenhum `course.instructor` escrito aí, mas é isso que a gem chama por padrão pra resolver o campo `instructor`. E ela faz isso pra cada curso da lista quando chega uma consulta como essa:

```graphql
{
  courses {
    title
    instructor {
      name
    }
  }
}
```

Se a consulta pedir só o `title`, o N+1 nem acontece. Ou seja, o mesmo código pode ter ou não o problema, dependendo do que o cliente pediu.

Pra esses casos, a própria gem tem o [Dataloader](https://graphql-ruby.org/guides/dataloader/overview_md.html){:target="_blank" rel="noopener"}, que junta os pedidos dos vários cursos e busca todos os instrutores de uma vez. Só que isso não é automático. Ele precisa estar habilitado no schema, e o campo `instructor` precisa buscar os dados por ele. Do jeito que está no exemplo, o N+1 continua.

Nos três casos, vale se perguntar se aquele código roda uma vez só ou uma vez pra cada item da lista. Se for pra cada item, o próximo passo é olhar quais associações ele acessa.

### Usando o Bullet

O [Bullet](https://github.com/flyerhzm/bullet){:target="_blank" rel="noopener"} é uma gem voltada pra desenvolvimento e testes. Ela acompanha as consultas do Active Record enquanto uma requisição roda e avisa quando:

- uma associação está sendo carregada repetidamente e talvez precise de carregamento antecipado
- uma associação foi carregada antecipadamente, mas ninguém usou
- talvez faça sentido usar um `counter_cache`, que guarda a contagem numa coluna em vez de contar os registros toda vez.

Uma configuração simples em `config/environments/development.rb` seria:

```ruby
config.after_initialize do
  Bullet.enable = true
  Bullet.rails_logger = true
  Bullet.add_footer = true
end
```

Aqui os avisos aparecem no log do Rails e no rodapé da página. No ambiente de teste, dá pra usar `Bullet.raise = true`, que levanta um erro quando o problema acontece e faz o teste falhar.

Só que ele depende do que é executado. Se o teste cria um único curso, não existe repetição pra detectar.

### Usando o Sentry

O Bullet ajuda enquanto a gente está desenvolvendo, mas e o N+1 que já foi pra produção? Aí uma ferramenta de monitoramento como o Sentry pode ajudar.

Se o tracing estiver configurado, o Sentry registra as consultas que cada requisição faz. Quando ele percebe um monte de consulta parecida, uma atrás da outra, abre uma issue avisando que ali pode ter um N+1.

Só que ele não avisa sobre qualquer repetição. Pela [documentação](https://docs.sentry.io/product/issues/issue-details/performance-issues/n-one-queries/){:target="_blank" rel="noopener"}, as consultas repetidas precisam somar mais de 50 ms e passar de uma quantidade mínima, que geralmente é cinco.

Então, se o Sentry não reclamou, não quer dizer que não tem N+1. Pode ser que ele ainda seja pequeno, como aquele da página com cinco cursos, e só apareça lá quando a lista crescer.

Por isso, um não substitui o outro. O Bullet ajuda a pegar o problema antes de ele subir, e o Sentry mostra o que está pesando com dados e acessos reais.

Beleza, agora sabemos como podemos identificar N+1 queries, vamos entender como podemos corrigir.

## Como corrigir com carregamento antecipado

A ideia por trás da correção é avisar o Active Record, antes do loop, que a gente vai precisar daquela associação. Assim ele busca tudo de uma vez. Isso se chama _eager loading_, ou carregamento antecipado.

O Rails oferece três métodos pra isso, e o que muda entre eles é a forma como os dados são buscados.

### `preload` (consultas separadas)

Vamos voltar pro nosso loop de cursos. A única coisa que muda nele é o `preload(:instructor)` na hora de buscar a lista:

```ruby
courses = Course.preload(:instructor).limit(3)

courses.each do |course|
  puts course.instructor.name
end
```

Com isso, a gente está dizendo pro Active Record "olha, eu vou precisar dos instrutores também". E aí, em vez de buscar um por um, ele faz assim:

```sql
SELECT * FROM courses LIMIT 3;
SELECT * FROM instructors WHERE id IN (10, 11, 12);
```

Primeiro ele busca os cursos, como antes. Só que agora ele olha quais são os instrutores desses cursos e pede todos de uma vez, naquele `IN (10, 11, 12)`. Essa ideia de juntar os IDs e buscar tudo de uma vez também é chamada de _batch loading_.

Depois é só entregar cada instrutor pro seu curso, e isso acontece em memória, sem voltar no banco. Quando o loop chega no `course.instructor`, ele já está lá.

E se fossem 100 cursos? Continuariam sendo 2 consultas, só a lista de IDs ficaria maior. Aquele **N** que crescia junto com a página deixou de existir.

Só que usar o `preload` nem sempre garante que o N+1 sumiu. Depende do que a gente faz dentro do loop. Pra ver isso, vamos trocar o exemplo e mostrar, em cada curso, quantas aulas já foram publicadas:

```ruby
courses = Course.preload(:lessons)

courses.each do |course|
  puts course.lessons.where(published: true).size
end
```

O `preload` faz a parte dele e carrega todas as aulas. O problema é o `where` dentro do loop. Ele não filtra as aulas que já estão em memória, ele monta uma consulta nova. E quando o `.size` pede o total, essa consulta roda no banco. Então o log fica assim:

```sql
SELECT * FROM courses;
SELECT * FROM lessons WHERE course_id IN (1, 2, 3);
SELECT COUNT(*) FROM lessons WHERE course_id = 1 AND published = TRUE;
SELECT COUNT(*) FROM lessons WHERE course_id = 2 AND published = TRUE;
SELECT COUNT(*) FROM lessons WHERE course_id = 3 AND published = TRUE;
```

As duas primeiras são do `preload`. As outras três são do `where` com o `.size`, uma pra cada curso, e olha o N+1 aí de novo.

O que a gente precisa é que as aulas já cheguem filtradas, pra não precisar do `where` no loop. Dá pra fazer isso criando no model uma associação que só traz as publicadas:

```ruby
class Course < ApplicationRecord
  has_many :lessons
  has_many :published_lessons, -> { where(published: true) }, class_name: "Lesson"
end
```

Agora é só carregar essa associação no lugar da outra:

```ruby
courses = Course.preload(:published_lessons)

courses.each do |course|
  puts course.published_lessons.size
end
```

O filtro foi parar dentro da consulta do `preload`, e o loop só conta o que já está em memória. Voltamos pra 2 consultas:

```sql
SELECT * FROM courses;
SELECT * FROM lessons WHERE published = TRUE AND course_id IN (1, 2, 3);
```

E se o filtro for nos próprios cursos? Por exemplo, mostrar só os cursos de instrutores ativos. Dá vontade de fazer isso:

```ruby
Course.preload(:instructor).where(instructors: { active: true })
```

**Só que esse código dá erro**. Como são duas consultas separadas, a primeira só conhece a tabela `courses`, e não tem como filtrar por uma coluna que está em `instructors`.

Então o `preload` resolve bem quando a gente só quer usar os dados da associação. Pra filtrar por ela, as duas tabelas precisam estar na mesma consulta, e é aí que entra o `eager_load`.

### `eager_load` (carrega com `LEFT OUTER JOIN`)

Com o `eager_load`, aquele filtro que deu erro no `preload` funciona:

```ruby
courses = Course.eager_load(:instructor).where(instructors: { active: true })

courses.each do |course|
  puts course.instructor.name
end
```

Isso porque, em vez de fazer duas consultas, ele junta as duas tabelas numa só:

```sql
SELECT courses.*, instructors.*
FROM courses
LEFT OUTER JOIN instructors
  ON instructors.id = courses.instructor_id
WHERE instructors.active = TRUE;
```

Se você não lembra o que é um `LEFT OUTER JOIN`, pensa assim comigo. O `JOIN` coloca cada curso do lado do seu instrutor, na mesma linha. E o `LEFT OUTER` diz que os cursos, que são a tabela da esquerda, entram no resultado mesmo quando não têm um instrutor.

No nosso caso, o `WHERE` ainda tira quem não tem instrutor ativo. Mas, sem esse filtro, um curso sem instrutor também apareceria na lista.

Como os dados dos dois já vieram juntos, o Active Record monta os cursos e os instrutores de uma vez. O loop roda sem voltar no banco, e o N+1 some do mesmo jeito.

Então é melhor usar sempre o `eager_load`, já que é uma consulta só? Depende do que a gente está carregando.

Cada curso tem um instrutor, então o banco devolve uma linha por curso, sem problema nenhum. Mas um curso tem várias aulas. Se a gente trocar o instrutor pelas aulas, com `Course.eager_load(:lessons)`, um único curso com três aulas volta assim:

| Curso | Descrição do curso | Aula |
| --- | --- | --- |
| Ruby básico | Aprenda Ruby do zero... | Variáveis |
| Ruby básico | Aprenda Ruby do zero... | Arrays |
| Ruby básico | Aprenda Ruby do zero... | Hashes |

É um curso só, mas ele veio três vezes, porque o `JOIN` cria uma linha pra cada aula. E vem tudo repetido, o nome, a descrição e qualquer outra coluna do curso.

Com três aulas, isso não pesa. Agora imagina 100 cursos com 50 aulas cada. São 5000 linhas, e os dados de cada curso vêm repetidos 50 vezes.

E nem sempre é uma consulta só. Se a página limita a quantidade de cursos com um `limit`, o Rails pode fazer uma antes, só pra descobrir quais são os IDs dos cursos daquela página.

Com o `preload` isso não acontece, porque os cursos vêm numa consulta e as aulas em outra. Por isso, quando a associação traz muitos registros e a gente não precisa filtrar por ela, ele costuma ser a melhor escolha.

### `includes` (o Rails escolhe)

E se a gente não quiser decidir entre um e outro? Dá pra usar o `includes` e deixar essa escolha com o Rails.

Se a gente só quer mostrar o nome do instrutor, ele faz duas consultas, igual ao `preload`:

```ruby
Course.includes(:instructor)
```

Mas, se a gente também filtra pelo instrutor, ele percebe que precisa das duas tabelas juntas e faz uma consulta só, igual ao `eager_load`:

```ruby
Course.includes(:instructor).where(instructors: { active: true })
```

Só que ele nem sempre consegue perceber. Aqui o filtro foi escrito como um hash, e o Rails entende que `instructors` é uma tabela. Se a gente escreve a condição como texto, ele não sabe o que tem ali dentro, e a consulta dá erro.

Nesse caso, a gente avisa com o `references`:

```ruby
Course.includes(:instructor)
      .where("instructors.name LIKE ?", "A%")
      .references(:instructors)
```

É como dizer "olha, esse texto aí usa a tabela `instructors`, então junta as duas".

Tem mais um cuidado, que aparece quando a gente filtra pelas aulas. Imagina que o curso de Ruby tem três aulas, mas só duas estão publicadas:

```ruby
courses = Course.includes(:lessons).where(lessons: { published: true })

courses.each do |course|
  puts "#{course.title}: #{course.lessons.size} aulas"
end
```

O que vai aparecer pro curso de Ruby? **2 aulas**, e não 3. O filtro deixou a terceira aula de fora da consulta, então, pro Active Record, é como se ela não existisse.

Se era isso que você queria, ótimo. Mas, se a ideia era listar os cursos com alguma aula publicada e mostrar o total de aulas, o número está errado e nada avisa. Com o `eager_load` acontece a mesma coisa.

## E o `joins`, não resolve?

Essa foi uma das minhas dúvidas estudando o assunto. Se o `eager_load` resolve o N+1 juntando as tabelas, o `joins` também não deveria resolver?

A diferença está no que cada um traz de volta. O `eager_load` junta as tabelas e traz os dados das duas. O `joins` também junta, mas só traz os dados dos cursos:

```sql
-- eager_load
SELECT courses.*, instructors.* FROM courses LEFT OUTER JOIN instructors ...

-- joins
SELECT courses.* FROM courses INNER JOIN instructors ...
```

Ou seja, com o `joins`, o banco até olha pra tabela de instrutores, mas não manda nada dela pra aplicação.

**Então quando ele não resolve?** Quando o loop pede o instrutor:

```ruby
courses = Course.joins(:instructor).where(instructors: { active: true })

courses.each do |course|
  puts course.instructor.name
end
```

O filtro funciona e só vêm os cursos de instrutores ativos. Mas o nome do instrutor não veio junto, então o Active Record volta no banco pra buscar, um por um. É o mesmo N+1 do começo do post.

Uma solução é trocar o `joins` pelo `eager_load`, como vimos antes. Outra é combinar o filtro com o carregamento separado da associação:

```ruby
courses = Course.joins(:instructor)
                .where(instructors: { active: true })
                .preload(:instructor)
```

Nesse caso, o `joins` filtra os cursos e o `preload` busca os instrutores que serão usados no loop. São duas consultas, mas sem uma nova consulta pra cada curso.

**E quando ele é suficiente?** Quando o loop não precisa do instrutor. Se a página filtra pelos instrutores ativos, mas só mostra o título do curso, não tem N+1 nenhum:

```ruby
courses.each do |course|
  puts course.title
end
```

Nesse caso, o `joins` é até melhor que o `eager_load`, porque não traz dados que ninguém vai usar.

Também dá pra usar o `joins` e pedir só a coluna que falta, com o `select`:

```ruby
courses = Course.joins(:instructor)
                .select("courses.*, instructors.name AS instructor_name")

courses.each do |course|
  puts "#{course.title}, com #{course.instructor_name}"
end
```

Agora o nome vem na mesma consulta, e o loop não volta no banco. Só repara que a gente usa `course.instructor_name`, e não `course.instructor.name`. Se chamar o `course.instructor`, o N+1 volta.

No fim das contas, corrigir o N+1 é avisar antes do loop o que a gente vai precisar, em vez de deixar o Active Record descobrir no meio do caminho.

Isso não quer dizer sair colocando `includes` em tudo. Carregar uma associação que ninguém usa também custa, porque são dados ocupando memória à toa. O que a gente quer é que o número de consultas pare de crescer junto com a lista.

Então, da próxima vez que você vir um loop acessando uma associação, dá uma olhadinha no log. Talvez tenha um N+1 ali.

Se quiser se aprofundar, o [guia oficial do Rails](https://guides.rubyonrails.org/active_record_querying.html#eager-load-associations){:target="_blank" rel="noopener"} tem uma parte só sobre carregamento de associações.

Espero ter ajudado a deixar esse assunto um pouco mais claro.

Até a próxima!
