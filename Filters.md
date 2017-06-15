## Calendar Filters ##

- [post_type_calendar_post_title](https://github.com/keesiemeijer/post-type-calendar/wiki/Filters#filter-post_type_calendar_post_title)
- [post_type_calendar_daily_html](https://github.com/keesiemeijer/post-type-calendar/wiki/Filters#filter-post_type_calendar_daily_html)
- [shortcode_atts_pt_calendar](https://github.com/keesiemeijer/post-type-calendar/wiki/Filters#filter-shortcode_atts_pt_calendar)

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

---
### Filter: shortcode_atts_pt_calendar

```php
apply_filters( 'shortcode_atts_pt_calendar',  array $out, array $pairs, array $atts, string $shortcode );
```
- ***array***  $out       - The output array of shortcode attributes.
- ***array***  $pairs     - The supported attributes and their defaults.
- ***array***  $atts      - The user defined shortcode attributes.
- ***string*** $shortcode - The shortcode name.

With this [WordPress filter](https://developer.wordpress.org/reference/hooks/shortcode_atts_shortcode/) you can filter the shortcode attributes before display.

Example to use the post type events for the shortcode:
```php
add_filter( "shortcode_atts_pt_calendar", 'calendar_post_type_events', 10, 4 );

function calendar_post_type_events( $out, $pairs, $atts, $shortcode ) {
	$out['post_type'] = 'events';

	return $out;
}
```