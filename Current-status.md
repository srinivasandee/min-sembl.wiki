## Sembl v1
Here's the current [Sembl repo](https://github.com/cathstyles/sembl). Parts reusable for the minimalist pairs-form of the game include:
* images and associated metadata
* bulk uploader for new images (which I believe is currently only doable through a command-line interface)
* the data model
* user accounts – name, bio, photo and associated game data
* data generated in the games (handcrafted 'sembl' text connecting a pair of images; individual and average ratings received for that sembl; rater of each sembl; sembler of the sembl; and date/time of the sembl's creation)
* code that randomly orders the images, at the point of the game's initiation, so that they appear in the array in the same order for each player but in a different order for each game
* code that reduces lag for the players by lining up the next few images in the background before the player scrolls down to the end of the array
* Bulk uploa
* Admin functions: see who has done what when, reset passwords etc