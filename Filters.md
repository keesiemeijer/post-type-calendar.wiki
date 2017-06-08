## Calendar Filters ##

- [post_type_calendar_post_title](https://github.com/keesiemeijer/post-type-calendar/wiki/Filters#filter-post_type_calendar_post_title)
- [post_type_calendar_daily_html](https://github.com/keesiemeijer/post-type-calendar/wiki/Filters#filter-post_type_calendar_daily_html)

Use these filters in your theme's functions.php file. It's recommended you create a [child theme](https://codex.wordpress.org/Child_Themes) first.

---
### Filter: post_type_calendar_post_title

```php
apply_filters( 'post_type_calendar_post_title', string $title, object $post, array $args );
```

#### Parameters:

- ***string*** `$title` - Post title used in the calendar.
- ***object*** `$post` - Post object.
- ***array*** `$args` - Arguments used for the calendar.


#### Example
In this example we use a custom field with a key `calendar_title` as the post title if it exists.

```php
add_filter( 'post_type_calendar_post_title', 'filter_calendar_post_title', 10, 3 );

function filter_calendar_post_title( $title, $post, $args ) {
	$meta_title = get_post_meta( $post->ID, 'calendar_title', true );

	if ( $meta_title ) {
		$title = $meta_title;
	}

	return $title;
}
```

---
### Filter: post_type_calendar_daily_html

```php
apply_filters( 'post_type_calendar_daily_html', string $html, object $post, array $args );
```

#### Parameters:

- ***string*** `$title` - Daily HTML for posts in the calendar.
- ***object*** `$post` - Post object.
- ***array*** `$args` - Arguments used for the calendar.

#### Example

```php
add_filter( 'post_type_calendar_daily_html', 'filter_calendar_html', 10, 3 );

function filter_calendar_html( $html, $post, $args ) {
	// Create your own HTML here
	// Or change the HTML returned from this plugin

	return $html;
}
```