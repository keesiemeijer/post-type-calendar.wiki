## Calendar Functions ##
- [get_calendar()](https://github.com/keesiemeijer/post-type-calendar/wiki/Functions#function-get_calendar)
- [get_current_calendar_date](https://github.com/keesiemeijer/post-type-calendar/wiki/Functions#function-get_current_calendar_date)
- [get_date_from_post](https://github.com/keesiemeijer/post-type-calendar/wiki/Functions#function-get_date_from_post)

Use these functions in your theme templates to display the calendar. It's recommended you create a [child theme](https://codex.wordpress.org/Child_Themes) first.

---
### Function: get_calendar

```php
function get_calendar( $posts = array(), $args = '' ])
```

Returns the calendar HTML.

#### Parameters:

- ***array*** `$posts` - Array with post objects to show in the calendar. The year and month for the calendar is taken from the first post (post_date).
- ***array*** | ***string*** `$args` - Optional calendar arguments
    - ***int*** `start_of_week` - Day to start on, 0-6 where 0 is Sunday.
    - ***string*** `linkto` -  Link to date archives or posts. Accepts: `post`, `date_archive` or empty string. Default: `post`
    - ***string*** `day_names` - Type of weekday names. Accepts: 'abbreviation', 'weekday' or 'initial'. Default 'abbreviation'.

#### Example
```php
<?php
// Get posts from June to show in calendar.
$args = array(
	'year'  => 2017,
	'monthnum' => 6,
);

$calendar_posts = get_posts( $args );

// display calendar and link post titles to date archives
echo \keesiemeijer\Post_Type_Calendar\get_calendar( $calendar_posts, array( 'linkto' => 'date_archive' ) );
?>
```

---

### Function: get_current_calendar_date

```php
function get_current_calendar_date()
```

Gets the calendar date depending on the current page.
- On date archives it returns the date archive date
- On other pages it returns the current date

Returns an array with date attributes.
Example:

```php
<?php
	$curr_date = \keesiemeijer\Post_Type_Calendar\get_current_calendar_date();
?>
```

The returned array (example)
```php
Array
(
    [timestamp] => 1325894400
    [last_day] => 31
    [year] => 2012
    [month] => 01
    [day] => 07
    [formatted] => January 7, 2012
)
```

---

### Function: get_date_from_post

```php
function get_date_from_post( $post [, $format = ''] )
```

Returns date attributes from a post's post date.

#### Parameters:
- ***object*** `$post` - Post object to get the date attributes from.
- ***string*** `$format` - [PHP date format](https://secure.php.net/manual/en/function.date.php)

Returns an array with date attributes

```php
<?php
// Get post with id 7
$post = get_post( 7 );
 
// get date attributes
$post_date = \keesiemeijer\Post_Type_Calendar\get_date_from_post( $post );
?>
```

The returned array (example)
```php
Array
(
    [timestamp] => 1325894400
    [last_day] => 31
    [year] => 2012
    [month] => 01
    [day] => 07
    [formatted] => January 7, 2012
)
```
