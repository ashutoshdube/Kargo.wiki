The dataset makes use of HDF5 data model to store data about audio tracks. The website for Million Song Dataset (MSD) provides reasons for using the data model as:
 
* The model was developed by NASA to handle large, heterogeneous and hierarchical data
* The data can be compressed while maintaining the I/O speed
* Libraries to work for HDF5 are free of charge and their wrappers are available in most of the languages.

The field level information about the dataset is available at:http://labrosa.ee.columbia.edu/millionsong/faq

However, while after going through the available documentation, one can see that the information provided about fields and the overall dataset is not intuitive is not intuitive. For instance, the "Metadata" group has a "genre" field in its "Songs" dataset. However, for the subset data used, none of the tracks had data for the field. The field had to be derived from the "artist_terms" dataset, which also gives just a hint of what the genre could be.

One thing that had been helpful was the diagrammatic representation of available datasets here:http://labrosa.ee.columbia.edu/millionsong/sites/default/files/AdditionalFiles/FileSchema.pdf

Also, the HDFView tool has been really helpful in analyzing the file structure.https://support.hdfgroup.org/products/java/hdfview/ 

Below is the list of groups, datasets, and fields from the dataset that have been used in the project for the purpose of analysis.


* Analysis
  * Songs
    * Duration
    * Loudness
    * Tempo

* Metadata
  * Songs
    * Artist Name
    * Artist Hotttnesss
    * Artist Familiarity
    * Artist Id
    * Artist Terms

* MusicBrainz
  * Songs
    * Year
   





