By default, the FAQ Manager Custom Post Type can be viewed on the single- and archive- pages. If you want to easily show the FAQs on a separate page or post, install the [Display Posts Shortcode plugin](https://wordpress.org/plugins/display-posts-shortcode/) from Bill Erickson. 

You can then use the shortcode like this to show FAQs on any page or post:

    [display-posts post_type="mc_faq_post_type"]

Use any argument available in the WordPress Codex.

## Other Examples

Show the FAQs in 2 columns

    [display-posts post_type="mc_faq_post_type" columns="2"]

When using the FAQ Page Template, you only need to define the amount of columns to use. The CPT has already been defined to make the use easier.

    [display-posts columns="2"]