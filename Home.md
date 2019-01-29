Welcome to the HelloWorld-Drupal-8 wiki!

The requirements for the module exercise we discussed are below. Please read through them carefully before beginning development. We're looking for a hand-coded module to help us understand your familiarity with the Drupal 8 API as well as your creative problem-solving skills. If you have any questions or if anything is unclear, please don't hesitate to reach out! Here are the requirements... 

Hello World Exercise

The goal of this exercise is for us to get to know how you go about programming a custom Drupal 8 module. There are two items you'll send back to us: 1) a zipped module folder and 2) a brief document describing the decision-making you used during the creation of the module.

Step 1. Install and enable the attached module (content_type_vocab_hello_world.zip). It will create a taxonomy vocabulary called "Sections" and a content type called "Hello World Article" that you'll need to use.

Step 2. Create the following terms in the Sections vocabulary:

"About Us" - make sure it's Enabled box is checked.
"Misc" - make sure it's Enabled box is checked.
"News" - make sure it's Enabled box is unchecked.
Note, the module does not have to create these terms automatically.

Step 3. Create 4 content nodes using the Hello World Article content type. Two nodes should be tagged with the "News" value only in the Sections field. The other two should be tagged once in the Sections field with "About Us" on one node and "Misc" on the last node. The module does not have to generate these nodes automatically.

Step 4. Set Bartik as the default theme if it isn't set as the default already.

Step 5. Read the requirements below...

* The text "Hello World!" should appear in bold typeface within a block on the right side of all Hello World Article pages only.
* A list of hyperlinked titles to all nodes that are of Hello World Article type, and are tagged with "Enabled" terms from the Sections vocabulary, should appear below the "Hello World!" text on Hello World Article pages.
* When viewing a Hello World Article on the Drupal site, the phrase "Content starts here!" should appear in an italic typeface as the first line of content on the page. 

<blockquote class="imgur-embed-pub" lang="en" data-id="a/PWLzO4d"><a href="//imgur.com/PWLzO4d"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

All of this functionality needs to be contained in one Drupal module. The only module's dependencies should be Drupal core modules and the content_type_vocab_hello_world module.
Additionally, the Views module cannot be used for this exercise.
Name the module "hello_world".
Compatible with Drupal 8.
Step 6. Briefly document how these feature will be built in written format, describing the thinking and approach to fulfilling the requirements. E-mail, Word or text file will suffice.

Step 7. Write the module.

