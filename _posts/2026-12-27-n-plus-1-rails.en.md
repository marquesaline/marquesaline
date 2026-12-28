---
layout: post
lang: en
lang-exclusive: ["en"]
page_id: post-n-plus-1-rails
title: "N+1 queries in Rails: what they are, how to find them, and how to fix them"
description: "Understand what the N+1 queries problem is, how to find it with logs, Bullet, and Sentry, and when to use preload, eager_load, includes, or joins in Rails."
permalink: "/n-plus-1-rails"
date: 2026-12-27
categories: ["Ruby on Rails", "Software Engineering"]
published: false
---

If you've ever worked with or studied an ORM, like Active Record, you've probably heard of N+1 queries. And even though it's a well-known problem, it still shows up every now and then.

So today we're going to look at what it is, how to find it in a Rails application, and how to fix it, going through the differences between `preload`, `eager_load`, `includes`, and `joins`.

To start, let's imagine a course platform with a very simple page that lists the courses and the name of each one's instructor:

```ruby
courses = Course.limit(10)

courses.each do |course|
  puts "#{course.title}, with #{course.instructor.name}"
end
```

The code is short, the result is right, and the tests pass. But it can make 11 database queries to show 10 courses. If the page starts showing 100, that's 101. If there are 1000... you get the idea.

That's N+1. Since nothing breaks and the page works, the problem can go unnoticed until the amount of data or traffic starts to grow.

## What is the N+1 queries problem?

The name describes the math. It's **1** query to fetch the main list, plus **N** additional queries, one for each item in the list, when the code accesses an association.

Going back to the courses page, the **1** is the query that fetches the 10 courses. But it doesn't bring the instructors' names, so, for each course the loop goes through, the application goes back to the database to ask who that course's instructor is.

With 10 courses, that's 10 questions, and that's our **N**. Add the first query, and we get to 11.

This math assumes each course has a different instructor. If some of them share the same one, Rails can reuse the result through the [query cache](/rails-caching) and go to the database fewer times, but each new instructor still costs one query.

These are the models behind this example:

```ruby
class Course < ApplicationRecord
  belongs_to :instructor
  has_many :lessons
end

class Instructor < ApplicationRecord
  has_many :courses
end
```

With three courses, the generated SQL looks like this (I simplified the queries in this post to make them easier to read):

```sql
SELECT * FROM courses LIMIT 3;
SELECT * FROM instructors WHERE id = 10 LIMIT 1;
SELECT * FROM instructors WHERE id = 11 LIMIT 1;
SELECT * FROM instructors WHERE id = 12 LIMIT 1;
```

The first query brings the courses, but only with each one's `instructor_id`. The name is in another table.

When the loop calls `course.instructor`, Active Record notices it doesn't have that object yet and goes to the database to get it. This is called _lazy loading_, because the association is only loaded when someone asks for it.

Just to be clear, lazy loading isn't a mistake. If we're going to show a single course, it makes perfect sense to fetch the instructor only when we need it.

It becomes a problem inside a loop, because Active Record fetches one instructor at a time, as the code asks for them. It doesn't know that, right after that, we're going to ask for the next course's instructor, and the next one, and the next one...

At this point, you may be wondering if this only happens in Active Record.

The answer is no. N+1 is a general data access problem, and it can show up whenever the code fetches a list and then fetches the related data for each item, one by one.

Django's ORM, for example, also loads relations on demand and offers `select_related` and `prefetch_related` to avoid this. You can even create an N+1 writing SQL by hand, all it takes is putting the query inside the loop.

What the ORM does is make the problem less visible. `course.instructor` looks like you're just accessing an attribute, but it can hide a trip to the database.

## Why is N+1 a problem?

Since that trip to the database is hidden, N+1 can go a long time without bothering anyone. The result on the page is right, and what it affects is performance.

And in the beginning, maybe not even that. With five courses in the database, that's 6 small queries, and the result shows up quickly anyway. The problem appears when the amount of data starts to grow, because the number of queries grows with it. And that's when we start to see performance problems.

To get a sense of how much this costs, imagine that each round trip between the application and the database takes 10 ms. That waiting time is the **latency**. The number is made up, but look at what happens as the platform gets more courses, each one with a different instructor:

| Courses on the page | Queries with N+1 | Time spent just waiting |
| --- | --- | --- |
| 5 | 6 | 60 ms |
| 100 | 101 | about 1 second |
| 1000 | 1001 | about 10 seconds |

Did you notice the code didn't change in any of the three rows? And each query, on its own, is still fast. What hurts is that one only starts when the previous one finishes, so those 10 ms keep adding up.

Now, if we fetched all the instructors at once, it would be just 2 queries, whether for 5 or 1000 courses. Counting only the two round trips in the example, the wait would be close to 20 ms. That's what we're going to do when we get to the fix.

Until we fix it, the first one to feel it is the person waiting for the result to show up. But the database feels it too, since it has to answer query after query and its connection stays busy that whole time.

And that's with just one person. If a lot of people open the same page at the same time, free connections start to run out, other requests have to wait in line, and we end up paying for more infrastructure to do the same work.

In the end, the people using the application start to notice it too, because the response time goes up even though no single query is slow.

So is every N+1 urgent? No, it depends on the context. If it's an internal screen that always lists five items, maybe no one will ever notice. But if it's a page with a lot of traffic and a list that keeps growing, sooner or later it will show up.

## How to find N+1 queries

### Looking at the logs

One way to find N+1 is to search your application's log for things that look like this:

```text
Course Load (0.4ms)  SELECT * FROM courses LIMIT 3
Instructor Load (0.2ms)  SELECT * FROM instructors WHERE id = 10 LIMIT 1
Instructor Load (0.2ms)  SELECT * FROM instructors WHERE id = 11 LIMIT 1
Instructor Load (0.2ms)  SELECT * FROM instructors WHERE id = 12 LIMIT 1
```

It's one query that fetches the list and, right after it, several identical queries where only the ID changes. It's the same pattern we saw at the beginning.

With a `has_many` association, it's a little different. If the page showed each course's lessons, the part that repeats would be the lookup by `course_id`:

```text
Course Load (0.4ms)  SELECT * FROM courses LIMIT 3
Lesson Load (0.3ms)  SELECT * FROM lessons WHERE course_id = 1
Lesson Load (0.3ms)  SELECT * FROM lessons WHERE course_id = 2
Lesson Load (0.3ms)  SELECT * FROM lessons WHERE course_id = 3
```

The table and the column change, but the shape is always the same. Notice that none of these queries is slow, so the thing to look for is the repetition, not how long each one takes.

Just be careful with one thing. If there's only one record, you'll see one course query and one instructor query, and nothing will look strange. N+1 only becomes visible with several records, when the number of queries grows along with the list.

### Looking for where the association is accessed

The extra query isn't always in the controller. Often it just does a `Course.limit(10)`, and the association is accessed somewhere else, by whatever receives those courses.

In a **view**, for example, all it takes is a loop like this:

```erb
<% @courses.each do |course| %>
  <p><%= course.instructor.name %></p>
<% end %>
```

Here the loop is still visible. In a **serializer**, which builds the JSON for an API, it's already harder to notice. This example uses the `active_model_serializers` gem:

```ruby
class CourseSerializer < ActiveModel::Serializer
  attributes :id, :title, :instructor_name

  def instructor_name
    object.instructor.name
  end
end
```

Looking only at this class, there's nothing wrong with it. It takes care of one course and fetches its instructor. But when the controller does `render json: Course.limit(10)`, the serializer runs once for each course, and each one makes its own query. The loop exists, but it's inside the gem.

With **GraphQL**, it's even more hidden. _Resolvers_ are the part of the code that fetches the value of each field. With the `graphql-ruby` gem, the course type could look like this:

```ruby
class CourseType < Types::BaseObject
  field :title, String, null: false
  field :instructor, InstructorType, null: false
end
```

There's no `course.instructor` written there, but that's what the gem calls by default to resolve the `instructor` field. And it does that for each course in the list when a query like this comes in:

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

If the query only asks for the `title`, the N+1 doesn't even happen. In other words, the same code may or may not have the problem, depending on what the client asked for.

For these cases, the gem itself has [Dataloader](https://graphql-ruby.org/guides/dataloader/overview_md.html){:target="_blank" rel="noopener"}, which gathers the requests from the different courses and fetches all the instructors at once. But that isn't automatic. It has to be enabled in the schema, and the `instructor` field has to fetch its data through it. The way it is in the example, the N+1 is still there.

In all three cases, ask yourself whether that code runs just once or once for each item in the list. If it's for each item, the next step is to look at which associations it accesses.

### Using Bullet

[Bullet](https://github.com/flyerhzm/bullet){:target="_blank" rel="noopener"} is a gem meant for development and testing. It watches Active Record queries while a request runs and warns you when:

- an association is being loaded repeatedly and may need eager loading
- an association was eager loaded, but no one used it
- it might make sense to use a `counter_cache`, which keeps the count in a column instead of counting the records every time.

A simple configuration in `config/environments/development.rb` would be:

```ruby
config.after_initialize do
  Bullet.enable = true
  Bullet.rails_logger = true
  Bullet.add_footer = true
end
```

Here the warnings show up in the Rails log and in the page footer. In the test environment, you can use `Bullet.raise = true`, which raises an error when the problem happens and makes the test fail.

But it depends on what gets executed. If the test creates a single course, there's no repetition to detect.

### Using Sentry

Bullet helps while we're developing, but what about the N+1 that's already in production? That's where a monitoring tool like Sentry can help.

If tracing is set up, Sentry records the queries each request makes. When it notices a bunch of similar queries, one after the other, it opens an issue warning that there may be an N+1 there.

But it doesn't warn you about just any repetition. According to the [documentation](https://docs.sentry.io/product/issues/issue-details/performance-issues/n-one-queries/){:target="_blank" rel="noopener"}, the repeated queries have to add up to more than 50 ms and go over a minimum count, which is usually five.

So if Sentry didn't complain, it doesn't mean there's no N+1. It may still be small, like the one on the page with five courses, and only show up there when the list grows.

That's why one doesn't replace the other. Bullet helps catch the problem before it ships, and Sentry shows what's hurting with real data and real traffic.

Okay, now that we know how to find N+1 queries, let's see how we can fix them.

## How to fix it with eager loading

The idea behind the fix is to tell Active Record, before the loop, that we're going to need that association. That way it fetches everything at once. This is called _eager loading_.

Rails offers three methods for this, and what changes between them is how the data is fetched.

### `preload` (separate queries)

Let's go back to our courses loop. The only thing that changes is the `preload(:instructor)` when we fetch the list:

```ruby
courses = Course.preload(:instructor).limit(3)

courses.each do |course|
  puts course.instructor.name
end
```

With this, we're telling Active Record "hey, I'm going to need the instructors too". And then, instead of fetching them one by one, it does this:

```sql
SELECT * FROM courses LIMIT 3;
SELECT * FROM instructors WHERE id IN (10, 11, 12);
```

First it fetches the courses, like before. But now it looks at who the instructors of those courses are and asks for all of them at once, in that `IN (10, 11, 12)`. This idea of gathering the IDs and fetching everything at once is also called _batch loading_.

Then it just has to hand each instructor to its course, and that happens in memory, without going back to the database. When the loop gets to `course.instructor`, it's already there.

What if there were 100 courses? It would still be 2 queries, just with a longer list of IDs. That **N** that grew along with the page is gone.

But using `preload` doesn't always guarantee the N+1 is gone. It depends on what we do inside the loop. To see that, let's switch the example and show, for each course, how many lessons have already been published:

```ruby
courses = Course.preload(:lessons)

courses.each do |course|
  puts course.lessons.where(published: true).size
end
```

`preload` does its part and loads all the lessons. The problem is the `where` inside the loop. It doesn't filter the lessons that are already in memory, it builds a new query. And when `.size` asks for the total, that query runs in the database. So the log looks like this:

```sql
SELECT * FROM courses;
SELECT * FROM lessons WHERE course_id IN (1, 2, 3);
SELECT COUNT(*) FROM lessons WHERE course_id = 1 AND published = TRUE;
SELECT COUNT(*) FROM lessons WHERE course_id = 2 AND published = TRUE;
SELECT COUNT(*) FROM lessons WHERE course_id = 3 AND published = TRUE;
```

The first two come from `preload`. The other three come from the `where` with `.size`, one for each course, and there's our N+1 again.

What we need is for the lessons to arrive already filtered, so we don't need the `where` in the loop. We can do that by creating an association in the model that only brings the published ones:

```ruby
class Course < ApplicationRecord
  has_many :lessons
  has_many :published_lessons, -> { where(published: true) }, class_name: "Lesson"
end
```

Now we just load this association instead of the other one:

```ruby
courses = Course.preload(:published_lessons)

courses.each do |course|
  puts course.published_lessons.size
end
```

The filter moved into the `preload` query, and the loop only counts what's already in memory. We're back to 2 queries:

```sql
SELECT * FROM courses;
SELECT * FROM lessons WHERE published = TRUE AND course_id IN (1, 2, 3);
```

And what if the filter is on the courses themselves? For example, showing only the courses from active instructors. It's tempting to do this:

```ruby
Course.preload(:instructor).where(instructors: { active: true })
```

**But this code raises an error**. Since these are two separate queries, the first one only knows about the `courses` table, and it can't filter by a column that's in `instructors`.

So `preload` works well when we only want to use the association's data. To filter by it, the two tables need to be in the same query, and that's where `eager_load` comes in.

### `eager_load` (loads with `LEFT OUTER JOIN`)

With `eager_load`, that filter that raised an error with `preload` works:

```ruby
courses = Course.eager_load(:instructor).where(instructors: { active: true })

courses.each do |course|
  puts course.instructor.name
end
```

That's because, instead of making two queries, it brings the two tables together in one:

```sql
SELECT courses.*, instructors.*
FROM courses
LEFT OUTER JOIN instructors
  ON instructors.id = courses.instructor_id
WHERE instructors.active = TRUE;
```

If you don't remember what a `LEFT OUTER JOIN` is, think about it this way. The `JOIN` puts each course next to its instructor, in the same row. And the `LEFT OUTER` says that the courses, which are the table on the left, are included in the result even when they don't have an instructor.

In our case, the `WHERE` still removes the ones without an active instructor. But without that filter, a course with no instructor would also show up in the list.

Since the data for both came back together, Active Record builds the courses and the instructors at once. The loop runs without going back to the database, and the N+1 goes away just the same.

So is it better to always use `eager_load`, since it's just one query? It depends on what we're loading.

Each course has one instructor, so the database returns one row per course, no problem at all. But a course has many lessons. If we swap the instructor for the lessons, with `Course.eager_load(:lessons)`, a single course with three lessons comes back like this:

| Course | Course description | Lesson |
| --- | --- | --- |
| Ruby basics | Learn Ruby from scratch... | Variables |
| Ruby basics | Learn Ruby from scratch... | Arrays |
| Ruby basics | Learn Ruby from scratch... | Hashes |

It's just one course, but it came back three times, because the `JOIN` creates one row for each lesson. And everything is repeated, the name, the description, and any other column the course has.

With three lessons, that's not a big deal. Now imagine 100 courses with 50 lessons each. That's 5000 rows, and each course's data is repeated 50 times.

And it's not always just one query. If the page limits the number of courses with a `limit`, Rails may run one before it, just to find out the IDs of the courses on that page.

With `preload` this doesn't happen, because the courses come in one query and the lessons in another. That's why, when the association brings a lot of records and we don't need to filter by it, `preload` is usually the best choice.

### `includes` (Rails chooses)

And what if we don't want to decide between one and the other? We can use `includes` and leave that choice to Rails.

If we just want to show the instructor's name, it makes two queries, just like `preload`:

```ruby
Course.includes(:instructor)
```

But if we also filter by the instructor, it realizes it needs the two tables together and makes just one query, like `eager_load`:

```ruby
Course.includes(:instructor).where(instructors: { active: true })
```

But it can't always figure that out. Here the filter was written as a hash, and Rails understands that `instructors` is a table. If we write the condition as text, it doesn't know what's in there, and the query raises an error.

In that case, we let it know with `references`:

```ruby
Course.includes(:instructor)
      .where("instructors.name LIKE ?", "A%")
      .references(:instructors)
```

It's like saying "hey, that text uses the `instructors` table, so join the two".

There's one more thing to watch out for, and it shows up when we filter by the lessons. Imagine the Ruby course has three lessons, but only two are published:

```ruby
courses = Course.includes(:lessons).where(lessons: { published: true })

courses.each do |course|
  puts "#{course.title}: #{course.lessons.size} lessons"
end
```

What's going to show up for the Ruby course? **2 lessons**, not 3. The filter left the third lesson out of the query, so, to Active Record, it's as if it didn't exist.

If that's what you wanted, great. But if the idea was to list the courses that have a published lesson and show the total number of lessons, the number is wrong and nothing tells you. The same thing happens with `eager_load`.

## What about `joins`, doesn't it solve this?

This was one of my questions while studying this topic. If `eager_load` solves N+1 by joining the tables, shouldn't `joins` solve it too?

The difference is in what each one brings back. `eager_load` joins the tables and brings the data from both. `joins` also joins them, but only brings the data from the courses:

```sql
-- eager_load
SELECT courses.*, instructors.* FROM courses LEFT OUTER JOIN instructors ...

-- joins
SELECT courses.* FROM courses INNER JOIN instructors ...
```

In other words, with `joins`, the database does look at the instructors table, but it doesn't send anything from it to the application.

**So when doesn't it solve the problem?** When the loop asks for the instructor:

```ruby
courses = Course.joins(:instructor).where(instructors: { active: true })

courses.each do |course|
  puts course.instructor.name
end
```

The filter works, and we only get the courses from active instructors. But the instructor's name didn't come with them, so Active Record goes back to the database to fetch it, one by one. It's the same N+1 from the beginning of the post.

One solution is to replace `joins` with `eager_load`, like we saw before. Another is to combine the filter with loading the association separately:

```ruby
courses = Course.joins(:instructor)
                .where(instructors: { active: true })
                .preload(:instructor)
```

In this case, `joins` filters the courses and `preload` fetches the instructors that will be used in the loop. That's two queries, but without a new query for each course.

**And when is it enough?** When the loop doesn't need the instructor. If the page filters by active instructors but only shows the course title, there's no N+1 at all:

```ruby
courses.each do |course|
  puts course.title
end
```

In this case, `joins` is even better than `eager_load`, because it doesn't bring data no one is going to use.

You can also use `joins` and ask only for the missing column, with `select`:

```ruby
courses = Course.joins(:instructor)
                .select("courses.*, instructors.name AS instructor_name")

courses.each do |course|
  puts "#{course.title}, with #{course.instructor_name}"
end
```

Now the name comes in the same query, and the loop doesn't go back to the database. Just notice that we use `course.instructor_name`, not `course.instructor.name`. If you call `course.instructor`, the N+1 comes back.

In the end, fixing N+1 means telling Active Record what we need before the loop, instead of letting it find out along the way.

That doesn't mean adding `includes` everywhere. Loading an association no one uses also has a cost, because it's data taking up memory for nothing. What we want is for the number of queries to stop growing along with the list.

So the next time you see a loop accessing an association, take a quick look at the log. There might be an N+1 there.

If you want to go deeper, the [official Rails guide](https://guides.rubyonrails.org/active_record_querying.html#eager-load-associations){:target="_blank" rel="noopener"} has a whole section on loading associations.

I hope this helped make the topic a little clearer.

See you next time!
