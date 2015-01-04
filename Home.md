Islandora Feeds (and Islandora Feeds Derivs) Cookbook

# Adding objects with only an OBJ datastream

Start off with a CSV file, like this one for example:

```
Title, Date published, Description, Rights
"Picture of a dog","2014-09-12", "A black dog.", "This image is in the public domain."
"Picture of a cat","2013-04-20", "An organge cat.", "This image is in the public domain."
"Picture of a snake","2014-12-16", "A scary snake.", "This image is in the public domain."
```

Create a Drupal content type that contains fields corresponding to the fields in your CSV file:

![Basic Drupal content type](https://dl.dropboxusercontent.com/u/1015702/linked_to/islandora_feeds/islandora_feeds_cookbook_drupal_content_type1.png)

Then, configure a Feeds Importer to map the fields in the CSV file to the fields in the Drupal content type, making sure the Importer is attached to the content type you just created:

![Feeds field mappings](https://dl.dropboxusercontent.com/u/1015702/linked_to/islandora_feeds/islandora_feeds_cookbook_feeds_mappings.png)

When you have saved your Feeds Importer settings, you are ready to import your CSV data. A sample Islandora object ingested from this data will look like this:

![Sample Object](https://dl.dropboxusercontent.com/u/1015702/linked_to/islandora_feeds/islandora_feeds_cookbook_sample_object_1.png)

# Adding objects with OBJ and MODS datastreams



# Adding objects with only a MODS datastream