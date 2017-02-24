#Welcome

Welcome to the Indivisible Somerville wiki! We'll be adding more to this as we get more projects.

## Intro to Ghost

Indivisible Somerville's website is build with the open-source blogging engine Ghost. We chose this because we wanted a way for members without a technical background to easily add content, while also giving our tech team the freedom and extensibility that comes with an open source platform designed with the tech-savvy in mind. We feel that Ghost is much better suited to handle both of these use cases than something like Wordpress, Squarespace, or a static website.

We host our production and staging site on Digital Ocean in Droplets. This is relatively cheap - certainly cheaper than paying for a Wordpress theme and hosting - and makes it easy to manage sites, make backups, and spin up new Droplets if something fails. 

Since we are not making changes to the Ghost engine (yet), this repo contains just the theme. On our staging droplet, we've set up a git repo at /var/www/ghost/content/themes. You can plug in the contents of this repo into a local or staging Ghost instance and it should update the appearance appropriately.