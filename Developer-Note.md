Note on use of `ajax_comments_init()` in `ajax_comments.module` (pasted from D7 README, may need updating)

  In `ajax.js`, the data can be posted one of two ways, using `$.ajax()` or if you're using a form, `form.ajaxSubmit()`.
  The first sets `$_POST['ajax_html_ids']` to an array of all the HTML ids, the latter sets it
  to an array of size 1 with all of the ids concatenated by commas.
  
## If you'd like to see how this affects us, do this:

  1. Comment out ajax_comments_init().
  2. Click reply to reply to a specific comment.
  3. Notice your form id is now `comment-form--2` because `$_POST['ajax_html_ids']` were sent with `$.ajax()` and
     received properly enabling `drupal_html_id` to do it's job.
  4. Press save on your new comment without any text so that it fails validation. The form is submitted with
     `form.ajaxSubmit()` and `$_POST['ajax_html_ids']` is set to an array of size 1 with the first entry being
     a concatenated list of ids.
  5. Since the ids weren't received properly, drupal_html_id thinks that comment-form is a good id.
  6. Your new form has the same id as the main comment form at the bottom of the page. 

