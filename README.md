# q54ral3
How much do REFERENCES constraints affect DELETE FROM in a relational database? (performance test)

What is this?
-------------

(<strong>short answer</strong>) I did a test to see how much
<code>REFERENCES</code> constraints, in which a table refers to another
table, affect the performance of
<code>DELETE FROM</code>.

(<strong>longer answer</strong>) I understood that REFERENCES
constraints between tables in a relational database affect the time
required for DELETE FROM.  I wanted to see the effect for myself, so I
ran a simple experiment.

Here is an explanation of the experiment &amp; the results.  The source
code for the experiment
is <a href="https://github.com/c3mnr0nz0yfgvxg4gi0sxhnwl9/q54ral3">q54ral3</a>
on Github.

The setup
---------

I used SQLite3 for the test.  I used
&#x201c;<code>PRAGMA foreign_keys = ON</code>&#x201d;
to tell SQLite3 to enforce <code>REFERENCES</code>
constraints.  Some of my tables had no such constraints.  Some had 1
constraint.  Some had 10 such constraints.

The results
-----------

Deleting about 18,181 rows from a table of 200,000 rows when
no other table uses a REFERENCES constraint on the 200,000-row
table required 0 seconds.

In a similar situation but with another table having a single
REFERENCES constraint on the 200,000-row table required 31 seconds.

In a similar situation but with another table having 10
REFERENCES constraints on the 200,000-row table required 397 seconds.

The schema
----------

I created 3 <em>pairs</em> of tables.

Each pair contains a Base table &amp; a Dep(endent) table.

The Base tables always have an integral primary key, an integer (that we
don't use), &amp; a text field (that we don't use).

Each Dep table has an integral primary key &amp; ten more columns
that contain primary keys from the corresponding Base table.

The &#x201c;0&#x201d; pair has no REFERENCES constraints at all.
In other words, 10 columns in each row of the <code>Dep0</code>
table refer to rows in the <code>Base0</code> table, but we don't
tell the databaes about that; we don't use a REFERENCES at all
when we create the <code>Dep0</code> table.

The &#x201c;1&#x201d; pair has exactly 1 REFERENCES constraint.
The <code>Dep1</code> table is like the <code>Dep0</code>
table except that exactly 1 of its columns is created with a
&#x201c;<code>REFERENCES Base1(base_id)</code>&#x201d; constraint.

The &#x201c;10&#x201d; pair has 10 REFERENCES constraints.
The <code>Dep10</code> table is like the <code>Dep0</code>
table except that 10 of its columns are created with
&#x201c;<code>REFERENCES Base1(base_id)</code>&#x201d; constraint.

(Sometimes I hate English descriptions.  This is one of those times.
See the code on Github.  Search for &#X201c;CREATE TABLE&#x201d;.)

The database initialization
---------------------------

We first stuff 200,000 rows into the 3 base tables:
<code>Base0</code>, <code>Base1</code>, &amp; <code>Base10</code>.
We know that their <code>base_id</code> columns will be
1..200000 for each table.  There are 2 other columns on each
table (an integer &amp; a TEXT), that we populate but don't use.

Then we insert rows into all 3 <code>Dep</code> tables.  We take
advantage of the knowledge that the ids of the <code>Base</code>
rows are on 1..200000.  It's unrealistic for an application, but
it mades it possible to ensure later that we'll delete rows that
aren't referenced by the Dep tables.

For each group of 10 rows in a Base table, we refer to all 10 of
those from a row in the corresponding Dep table.  Then we skip the
11th row (so we can delete it later).  Then the next row in the Dep
table referes to the next 10 rows in the Base table.

The test
--------

Once the database is setup, we delete every 11th row from each
Base table; we note the time required to do it.  Remember that
the Dep tables refere to 10 rows from their Base tables, then
skip the 11th row, then repeat.  So every 11th row can be deleted
without error.

How to bypass the run-time cost
-------------------------------

My motivation was curiosity, not a problem that needed solving.
Nevertheless, if you have a performance problem with
<code>DELETE FROM</code> &amp; you suspect that <code>REFERENCES</code>
constraints might be the cause, read on.

On SQLite3, if you want it to check REFERENCES constraints, you must
send it &#x201c;<code>PRAGMA foreign_keys = ON</code>&#x201d; soon after
connecting to it.  If you don't send it that pragma, it won't check
the <code>REFERENCES</code> constraints &amp; you won't pay the cost for
them during <code>DELETE FROM</code>.  (I did not check this, but it's
what the documentation says.)

Other databases might have their own way of disabling
<code>REFERENECES</code> constraint checks.  Or you might be able to
remove the REFERENCES constraint from a table before DELETE FROM a table
that's the target of those REFERENCES.  I did not try these.
 
      that's the target of those REFERENCES.  I did not try these.</p>

