Welcome to our Developer Documentation!

As of our 3.0 release, there are dozens of actions and filters that developers may use to extend our plugin to suit their specific needs.  If you find that the existing filters are insufficient for your use case, feel free to create an issue proposing a new filter or action and we're more than happy to consider it.
If you've never used the Hooks (actions and filters) API in WordPress, you're in for a treat!  If you're coming from a non-WordPress programming background - consider actions and filters (known collectively as hooks) to be a type of observer paradigm, an event bus, or a simplified pub-sub system.

Actions and filters are nearly identical, outside of a fairly small, but important, distinction. Actions expect to be hooked into with a function (or a method) that does **not** return a value.  It may execute a function, spawn a process, or echo a string or HTML - but it should not return a value. Filters, on the other hand, expect a value to be returned.  Not understanding these differences can cause loads of frustration for programmers that are new to WordPress. 

For more information on this API in WordPress, [visit the documentation](https://codex.wordpress.org/Plugin_API#Hooks.2C_Actions_and_Filters).

Note: Examples below will use anonymous functions.  If you plan on releasing a plugin that intends on functioning with PHP 5.2, or if it's important to you that other developers can unhook your functions - don't use anonymous functions.

## Actions
### `do_action( "gc_{$this->direction}_items", $mapping );`

This action fires upon syncing items with GatherContent.  

The dynamic `$this->direction` can be either `push` or `pull`, resulting in a hook name of `gc_pull_items` or `gc_push_items`.

The `$mapping` variable is the actual post object, represented by a `Mapping_Post` object, which is a wrapper for the WP_Post object, decorated with additional data surrounding the mapping of this object.

#### Example

```php

// Executes a specific function every time a WooCommerce product with a specific Gather Content template is pushed.
add_action( 'gc_push_items', function( $mapping ) {
	$template = $mapping->get_template();
	if ( 'product' === $mapping->post->post_type && 'special_product_template' === $template  ) {
		execute_special_function();
	}
} );

```
--
### `do_action( 'wp_async_save_post_gc_templates', $post_id, $post );`

A hook similar to 'save_post', but fires asynchronously whenever the template-mapping posts are saved.

--
### `do_action( 'gc_mapping_pre_post_update', $post_data );`

An hook that fires before a template-mapping post is updated.

--
### `do_action( 'gc_mapping_pre_post_create', $post_data );`

An hook that fires before a template-mapping post is created.

--
### `do_action( 'wp_async_gc_pull_items', $mapping_post );`

An asynchronous hook that compliments the `'gc_pull_items'` hook.

--
### `do_action( 'wp_async_gc_push_items', $mapping_post );`

An asynchronous hook that complements the `'gc_push_items'` hook.

--
### `do_action( 'gc_sync_items_result', $result, $this );`

Hook that fires after a sync has performed (either a push or a pull). The first parameter, `$result` is the result of the sync process, and will be either the post ID (for a pull), the GatherContent item (for a push), or a `WP_Error` object if a failure occurs. The second parameter, `$this` represents the Push or Pull object.

--
### `do_action( 'gathercontent_loaded' );`

This action fires when plugin is first loaded, and before it is initiated. You can use this to load functionality that is GatherContent specific.

#### Example

```php

// Executes when the GatherContent plugin is first loaded.
add_action( 'gathercontent_loaded', function() {
	// Include gathercontent modifications.
	require_once 'gathercontent-modifications.php';
} );

```
--
### `do_action( 'gathercontent_init', $general );`

This action fires when the plugin is fully initiated, and only occurs in the admin. It is passed the GatherContent General object, which is a wrapper for all the GatherContent objects.

The below is a somewhat contrived example to remove the GatherContent metabox and functionality from the post-edit screen.

#### Example

```php

// Executes when the GatherContent plugin is first initiated.
add_action( 'gathercontent_init', function( $general ) {
	// Need to check if the single_ui object is instantiated.
	// It won't be if the GatherContent connection settings have not been filled out.
	if ( $general->single_ui ) {
		remove_action( 'admin_enqueue_scripts', array( $general->single_ui, 'ui' ) );
	}
} );

```
--
### `do_action( 'gathercontent_field_type_underscore_template', $this );`

This action is fired on the field type underscores template.

Each field type internally hooks in here to add additional underscore templating. 

--
### `do_action( 'gathercontent_field_type_option_underscore_template', $this );`

This action is fired inside the <select> element for WP data types. It can be used to add additional options to the underscore template.

## Filters
--
### `apply_filters( 'gc_prepare_js_update_data_for_posts', $post_updates );`
--
### `apply_filters( 'gathercontent_localized_data', $args );`
--
### `apply_filters( 'gc_admin_notices', $notices );`
--
### `apply_filters( 'gathercontent_importer_custom_field_keys', $meta_keys );`
--
### `apply_filters( 'gathercontent_importer_custom_field_keys_blacklist', $keys );`
--
### `apply_filters( 'gc_media_location_options', $options );`
--
### `apply_filters( 'gathercontent_register_field_types_handlers', $this->core_types );`
--
### `apply_filters( 'wpseo_save_metaboxes', array() );`
--
### `apply_filters( "gathercontent_importer_section_{$id}", $section, $this );`
--
### `apply_filters( "gathercontent_importer_field_{$this->id}_{$id}", $field, $this );`
--
### `apply_filters( "{$this->option_name}_default_options", $this->options );`
--
### `apply_filters( 'gc_get_element_value', $val, $this->element, $this->item );`
--
### `apply_filters( "gc_can_append_{$field}", $can_append, $this->element, $this->item );`
--
### `apply_filters( 'gc_only_update_if_newer', true );`
--
### `apply_filters( 'gc_media_objects', $attachments, $post_data );`
--
### `apply_filters( 'gc_update_wp_post_data', $post_data, $this );`
--
### `apply_filters( 'gc_new_wp_post_data', $post_data, $this );`
--
### `apply_filters( 'gc_get_element_terms', $terms, $this->element, $this->item );`
--
### `apply_filters( 'gc_sanitize_meta_field', $this->element->value, $this->element, $this->item );`
--
### `apply_filters( 'gc_sanitize_media_field', $this->element->value, $this->element, $this->item );`
--
### `apply_filters( 'gc_content_image', $img, $media, $attach_id, $post_data );`
--
### `apply_filters( 'gc_content_gallery_shortcode', $shortcode, $gallery_ids, $post_data );`
--
### `apply_filters( 'gc_media_replacements', $replacements, $attachments, $post_data );`
--
### `apply_filters( 'gc_replace_attachment_data_on_update', false, $attachment );`
--
### `apply_filters( 'gc_update_gc_config_data', $config, $this );`
--
### `apply_filters( "gc_get_{$post_column}", $value, $this );`

This filter allows you to modify the WordPress post data before it is pushed to GatherContent. The dynamic portion, `$post_column`, represents the column in the post table being transferred to GatherContent. The first parameter, `$value`, is the value of that post data column, and the second parameter, `$this`, is the Push object. Be sure to rename it in your filter, as using `$this` will throw errors. In the example below, it's named `$gc_push`.

```php
// Fix mentions of GatherContent which are not title-cased before pushing to GatherContent.
add_filter( 'gc_get_post_content', function( $value, $gc_push ) {
	$value = str_replace( 'gathercontent', 'GatherContent', $value );
	return $value;
}, 10, 2 );
```
--
### `apply_filters( 'gc_field_type_names', $types );`

This filter allows you to modify the GatherContent field-types nice names.

```php
add_filter( 'gc_field_type_names', function ( $names ) { 

	$names['text_rich']  = 'Text - Rich'; // Default is 'Rich Text'.
	$names['text_plain'] = 'Text - Plain'; // Default is 'Plain Text'.

	return $names;
} ); 
```
--
### `apply_filters( "gc_template_args_for_{$this->template}", $this->args, $this );`

The GatherContent plugin uses template views to handle outputting markup. Using this filter, you can modify the arguments sent to those templates. `$this` refers to the View object.

```php
add_filter( 'gc_template_args_for_tmpl-gc-mapping-defaults-tab', function ( $args ) { 

	// Get all non-public post-types and add them to the list of available mapping post types.
	$post_types = get_post_types( array( 'public' => false ), 'objects' );

	foreach ( $post_types as $type ) {
		$args['post_type_options'][ $type->name ] = $type->labels->singular_name;
	}

	return $args;
} ); 
```

--
### `apply_filters( "gc_prepare_js_data_for_$type", $args, $type, $item );`

Filters the data being sent to the JavaScript Backbone collection for each WordPress post and GatherContent item. You would likely only use this filter if you wanted to send additional post or item-related data to JavaScript.

The dynamic `$type` can be either `post` or `item`, resulting in a hook name of `gc_prepare_js_data_for_post` or `gc_prepare_js_data_for_item`. The `$type` variable is also provided as the 2nd parameter to the filter.

The `$args` variable is the array of data for that post or item, prepared for JavaScript.
The `$item` variable will be the GatherContent item or `null`. It will only be `null` if using the `gc_prepare_js_data_for_post` filter, and that particular post does not have an associated GatherContent item.

```php
add_filter( 'gc_prepare_js_data_for_post', function( $args, $type, $item ) {

	// Send the post date to JavaScript.
	$args['post_date'] = get_the_time( 'm/d/Y', $args['post_id'] );
	
	return $args;
} );
```
--
### `apply_filters( 'gathercontent_settings_view_capability', 'publish_pages' );`

This filter allows you to change the capability that a user must have in order to view the GatherContent settings page. The default is `'publish_pages'`.

#### Example

```php

// Change so that only users with the 'manage_options' capability
// can view the GatherContent settings pages, instead of any users
// with the 'publish_pages' capability, the default.
add_filter( 'gathercontent_settings_view_capability', function( $general ) {
    return 'manage_options';
} );

```

--
