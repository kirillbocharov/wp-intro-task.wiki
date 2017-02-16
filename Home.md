# Wordpress introductional task

## Prerequisites
In order to start your development on that task, you should use Github's Fork button to create your own copy of this repository. When committing, you should prepend task id to your commit description, e.g. "WPINTRO-123, Favicon change".

### HOWTO
The site uses _Studio 24 WordPress Multi-Environment Config_. It allows the site to be easily deployed via Jenkins or any other CD software. It is assumed that you'll have the same database connection details as specified in `wp-config.development.php` (but if it's not comfortable for you, you can amend this config file, however that shouldn't be done for any of real websites). So basicly, to bring the site to work on your local machine, you should: 
1. Create an apache/nginx vhost with hostname `wpintro.itr`
2. Clone repository to your vhost's document root
3. Copy the latest WordPress engine **without** `wp-content/` directory to your document root. _Don't worry, it won't get into git as it is excluded from tracking using `.gitignore`._

## TASK: WPINTRO-2
We have a contact form built using [Contact Form 7](https://contactform7.com/docs/) plugin. For some reason it stopped work and we need it to get fixed. This form is named "Contact us" and placed at the bottom of homepage.

## TASK: WPINTRO-3
In order to comply with [EU Cookie Law](https://www.cookielaw.org/the-cookie-law/) we'd like to have some cookie presense notice on our site. There are no wishes except we don't want it to be too intrusive.

### HOWTO
Consider using and installing one of free existing plugins.

## TASK: WPINTRO-4
There's a [page](http://wpintro.itr/hotel/) which lists types of hotel rooms. Currently the layout is hardcoded and our content managers aren't able to fill that out properly. We'd like you to create an user-friendly interface for our staff to be able to do their job. Currently we're going to have only 3 types of rooms, so you can hardcode this count if it helps you. 

Here's the list of things that we need to be able to change:
* Promo header (currently: "Room types")
* Promo subheader (currently: "super comfortable rooms")

Those should be changable for all three of blocks:
* Room photo (currently: placeholder with label "242x200")
* Room type name (currently: "Room 1")
* Room description (currently: "Room description")
* Yellow button text (currently: "Book now")
* Yellow button link
* Grey button text (currently: "More info")
* Grey button link

### HOWTO
New template should be created _within child theme_. **No modifications to parent theme** `illdy` **should be made at all.**
Currently we're using [Advanced Custom Fields](https://www.advancedcustomfields.com/) plugin, so it would make sense to use it for creating UI for that layout. As there are no repeater field (it is distributed as a separate paid plugin), you could create just 3 (let's stick with 3 types of rooms as done in hardcoded page now) sets of fields. It's better to use ACF's tab functionality to separate logically independent elements from each other.

## TASK: WPINTRO-5
We're not happy with our current [Booking system](http://wpintro.itr/book-a-reservation/), so we want you to create a new one. This plugin shouldn't affect in any way the page mentioned in WPINTRO-4.

The basic requirements are:

1. We should be able to add and alter the room types. Room type should be specified just by it's name. User should be able to select room name just by using a dropdown box.
2. We should be able to add rooms. Due to constantly changing demands from our customers we should be also able to alter and delete rooms. Room is represented by following fields:
  * Room number
  * Floor
  * Room type
3. When user makes a reservation, system should automatically assign a free room of selected type. Making a reservation, user should provide following details:
  * Name * 
  * Email *
  * Phone number *
  * Arrival date *
  * Departure date *
  * Room type *
  * Comments
  Arrival and departure date should be chosen using a calendar.
4. We should be able to see all the reservations for selected room.
5. The code should be well-documented and populated with [custom hooks](https://developer.wordpress.org/plugins/hooks/custom-hooks/). For example, other plugins should be able to handle successful booking event and modify the room assignation before the reservation is saved.

### HOWTO
Consider using [custom post types](https://codex.wordpress.org/Post_Types#Custom_Post_Types) along with [post meta](https://codex.wordpress.org/Post_Meta_Data_Section) for this piece of functionality. Using custom post type, the `Room` entity could be a _post_ entry whilst `Room Type` is a _post category_. 

## TASK: WPINTRO-6
We now like want mail notifications for our reservation system. We should be able to change and email address where all the notifications come in wordpress admin.

### HOWTO
Create a separate plugin and use the hooks implemented in your plugin.