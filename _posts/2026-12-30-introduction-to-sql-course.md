---
layout: post
title: "New: An Interactive Introduction to SQL"
author: Evan Kuhn
date: 2026-12-30 16:45:00 -0800
categories: databases
description: A free, hands-on SQL course that runs entirely in your browser
image: /images/introduction-to-sql-course.jpg
---

![The word SQL next to a database icon, in white and blue on a dark navy
background](/images/introduction-to-sql-course.jpg){: width="1400" height="788"}

I've added a new section to this site: [Courses](/courses/). The first one is
[Introduction to SQL](/courses/sql/), an interactive course that takes you from your first `SELECT`
to joins, window functions, and designing your own tables.

## How It Works

Every lesson has a short explanation, an example query you can edit and run, and one or two
exercises. When you check an answer, your query runs against a fresh copy of the data and its
results are compared with the expected ones, so any query that gets the right answer counts. If
you get stuck, there are hints and solutions.

The queries run on a real SQLite database inside your browser, so there's nothing to install or
sign up for. Your progress and drafts are saved in your browser, so you can pick up where you left
off.

The example data is a small community plant nursery, with three tables: `members`, `plants`, and
`orders`. It's small enough to keep in your head, but big enough to make joins and grouping
interesting.

## What It Covers

The course has 22 short lessons in six parts:

- **Basics:** what SQL is, `SELECT`, and `DISTINCT`
- **Filtering:** `WHERE`, `AND`/`OR`/`NOT`, `IN`, `BETWEEN`, `LIKE`, and `NULL`
- **Sorting and summarizing:** `ORDER BY`, `LIMIT`, aggregate functions, `GROUP BY`, and `HAVING`
- **Combining tables:** inner joins, left joins, and `UNION`
- **Going further:** subqueries, `CASE`, common table expressions, and window functions
- **Changing data and designing tables:** `INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`,
  constraints, views, indexes, and using SQL safely from your own programs

Most of what you'll learn carries over to PostgreSQL, MySQL, and SQL Server, and the lessons point
out the notable differences.

[Start the course](/courses/sql/) whenever you're ready.
