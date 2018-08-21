# Getting Started (Systems Administrator)

You will probably be most interested in knowing how to install the portal software. Before this happens, though, we would like to introduce you to the main components of the system.

The portal is a combination of technologies. Strictly speaking, it runs the Spotlight add-on for a Project Blacklight instance. Spotlight is WYSIWYG system common within academic libraries that allows curators to create and display library materials online. The web application's code base is written in Ruby using the Rails framework. The portal uses the indexing software, Solr, to power its data display and search. Solr, in turn, gets its data from an external OAI-PMH feed; it is assumed that you or the portal manager will already have access to your own OAI feed and have a certain familiarity with the records it contains. Configuration and account data is stored in a Postgres database. These three systems (Spotlight, Solr, and Postgres) are the main components of the portal, and each is run and deployed as a container within Docker.

### The main hurdles to getting the systems up and running

#### variable configuration
Before the system can be deployed, two separate files containing vital system variables need to be updated according to your individual specifications. These files are the `.env.example` file, which is found in the root of the repository, and the `all.yml` file, which is located within the `group_vars` folder. Each file contains notes and example entries to help you get started. If at any time your deployment seems to fail, go back and check that you have configured your variables correctly.

#### Mapping data from OAI to Solr
In order for the portal to have items show up on its front-end, it needs to have records harvested from an OAI feed, mapped to a Solr schema, and placed into the Solr index. Pending any custom display or programming on your part, a portion of this work has already been done. You do not need to edit the Solr schema. As it currently stands, records that have been successfully put into the Solr index should show up on the front-end without further work. The main part of the work is in the initial mapping. This [file](https://github.com/WSULib/state-portal/blob/master/solr/config/data-config.xml) should be updated. Please work with your portal manager to configure it correctly before/while you deploy Solr.

Now onto the [installation section](installation.md).