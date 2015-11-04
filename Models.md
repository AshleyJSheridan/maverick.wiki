#Models
The models are where you handle the data in your application, whether that be retrieving or storing data in a database, saving to a file, or calling an API. To aid in querying a database, there is an ORM based loosely on the ActiveRecord pattern that allows you to build DB queries in an OOP manner.

To create a model, just make an empty class in the <code>maverick/models</code> directory. This will be autoloaded as required when you call it, e.g.:

```php
$data = content::get_all_from_test_table();
```

One thing to note is that all methods in a model class should be static.

##<a name="select-queries"></a>Select Queries
Selects are generally the most typical types of queries in a website, and a simple one to retrieve all records in a given table would look like this:

```php
$data = db::table('table_name')->get();

return $data->fetch();
```

All queries start with a line like <code>db::table()</code> as this instructs the <code>db</code> class what table in the database you will be operating on. From there, you can chain on various methods to generate more complex queries.

The example above uses a plain <code>get()</code> call, which is the equivalent to:

```sql
SELECT *
```

If you want to specify individual fields you want to fetch, or even use functions like <code>COUNT()</code> then you would pass in an array of values to <code>get()</code> like so:

```php
->get(array('t.*', 'COUNT(t.id) AS total'));
```

This is particularly useful if you're using aggregate functions in your queries.

###<a name="where-clauses"></a>WHERE Clauses
To add a <code>WHERE</code> clause to your query, you could chain on the <code>where()</code> method:

```php
$data = db::table('table_name')
	->where('somefield', '=', db::raw('value')
	->where('otherfield', '!=', db::raw('another value')
	->get();
```

You will note that you can chain on multiple <code>where()</code> calls as required. Each one accepts three parameters:

1. the field you're operating on
1. the condition
1. the value

Note that 2 and 3 can be interchanged, as it doesn't matter much where you put them in the resulting SQL query. Also note the used of the <code>db::raw()</code>call, which triggers the query builder to pass this to the PDO call as a parameter and not a literal. This is to ensure that your queries are properly sanitised.

The condition part can be one of the following:

* <code>=</code>
* <code>!=</code>
* <code>&lt;</code>
* <code>&gt;</code>
* <code>&lt;=</code>
* <code>&gt;=</code>

Any other conditions mean the whole <code>where()</code> call is ignored.

There are more types of <code>WHERE</code> clauses, and these have additional chain methods by which to call them:

```php
->whereIn('t.id', array(1,3) )
->whereNotIn('t.id', array(1,3) )
->whereLike('t.name', db::raw('jo') )
```
The first two methods use the supplied arrays to create standard queries like:

```sql
WHERE t.id IN (1,3)
WHERE t.id NOT IN (1,3)
```

The array values are automatically parameterised with PDO, there is no need to run the <code>cd::raw()</code> method on them first to force this.

The <code>whereLike()</code> method creates a query like the following:

```sql
WHERE t.name LIKE '%jo%'
```

_Additional features for more fine-grained control over the placement of wildcards will be coming with future updates._

These accept a field as the first parameter and an array of values as the second. The array will be passed to PDO as a series of parameters.

###<a name="having-clauses"></a>HAVING Clauses
The syntax of this method is the same as the standard WHERE method.

###<a name="join-clauses"></a>JOIN Clauses
When you need to join additional tables it will be necessary to chain on a <code>join()</code> call. This takes on the following syntax:

```php
->leftJoin('table2 AS t2', array('t2.id', '=', 't.id') )
```

The latter part is similar to the <code>where()</code> call, in that you specify the fields and condition of the join. The first argument is just referring to the table you're joining and giving it a reference name.

If you wish to join a table based on more than one condition, you can pass a multi-dimensional array as the second argument:

```php
->leftJoin('table2 AS t2', array(
	array('t2.id', '=', 't.id'),
	array('t2.display', '=', db::raw('yes')),
))
```

This also demonstrates using escaped parameters within the <code>JOIN</code> clause.

Joins can be any of the following type:

* <code>left</code>
* <code>right</code>
* <code>outer</code>

And the method calls are named as after the type of join.

###<a name="group-by-clause"></a>GROUP BY Clause
When you want to group the results, you would use this clause. It takes the following syntax:

```php
->groupBy('field')
```

###<a name="order-by-clauses"></a>ORDER BY Clause
When you need to order the results, you would add an <code>orderBy()</code> to your query chain. You can specify as many of these as you need, and the query builder will add them to the resulting query.

```php
->orderBy('field', 'direction')
```

The direction is one of either <code>asc</code> or <code>desc</code> and specifies how this field is organised.

##<a name="insert-queries"></a>INSERT Queries
Insert calls take a simple form, and will only use the <code>table()</code> and <code>insert()</code> calls:

```php
$insert = db::table('table_name')
	->insert(array('field1'=>'some value', 'field2'=>date("ymd His") ) );
```

The array that is passed to <code>insert()</code> is associative, and each array key should correspond with the name of a field in your table.

A bulk insert takes the same form, but the array passed is a multidimensional, like so:

```php
$insert = db::table('table_name')
	->insert(array(
		array('field1'=>'some value', 'field2'=>'value2' ),
		array('field1'=>'some value', 'field2'=>'value2' ),
		array('field1'=>'some value', 'field2'=>'value2' ),
));
```

The query builder will look at the type of array you've passed it and determine how to deal with the data.

If you need to retrieve the last automatically insert ID (from an `auto_inc` field) you can use the `->fetch()` call on the query object and it will return this value:

```php
$element_id = db::table('maverick_cms_form_elements')
	->insert(array(
		'form_id' => $form_id,
		'element_name' => $element['name'],
		'type' => $element['type'],
		'display' => $element['display'],
		'label' => $element['label'],
		'placeholder' => $element['placeholder'],
		'value' => $element['value'],
		'display_order' => $element['display_order'],
		'class' => $element['class'],
		'html_id' => $element['html_id'],
	))->fetch();
```
###<a name="insert-ignore-queries"></a>INSERT IGNORE Queries
Sometimes you may need to perform inserts but ignore and discard rows that collide with primary keys or unique indexes. In these cases, the simplest option is to use the `INSERT IGNORE` method:

```php
$insert = db::table('table_name')
	->insertIgnore(array('primary_key_field'=>'1234', 'field2'=>date("ymd His") ) );
```

If the primary key `1234` already exists in the `primary_key_field` then the insert will be discarded.

###<a name="insert-on-duplicate-key-update-queries"></a>INSERT ... ON DUPLICATE KEY UPDATE Queries
It's not always appropriate to just discard rows, and sometimes you may actually want to update a row if it exists, or insert it if it doesn't. For situations like these, the following can be used:

```php
$insert = array('group_name'=>$group_name);
$update = array('group_name'=>$group_name);

$group_id = db::table('groups')
	->insertOnDuplicate($insert)
	->updateOnDuplicate($update)
	->get('id')
		->fetch();
```
_Note the use of two new methods for inserting and updating the database. This is because the order of the chainable methods can be moved around to have the update one before the insert one, but the query builder will always know what to do_

One key thing to remember here is that the field within the `get()` call (there should only be one field as this is still really an SQL insert query) is the primary key that will be used in the `id=LAST_INSERT_ID(id)` part of the query, to ensure that the primary key is not updated to a new one if the row is updated, which could lead to side effects in your application.

##<a name="update-queries"></a>UPDATE Queries
An update query is like an insert, with the exception of a <code>WHERE</code> clause which limits the scope of the updates:

```php
$update = db::table('test')
	->where('field', '=', db::raw('some value') )
	->update( array('other_field'=>db::raw('different value') ) );
```

The main difference is that the array passed to <code>update()</code> is a single dimension only.

##<a name="delete-queries"></a>DELETE Queries
These are even simplere, and just accept a <code>table()</code>, a <code>where()</code> (or many), and a <code>delete()</code> call:

```php
$delete = db::table('table')
	->where('id', '=', db::raw(10))
	->delete();
```