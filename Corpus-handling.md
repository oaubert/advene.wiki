# Corpus handling

The main Advene interface directly interacts with a single package, analysing a single video. However, multiple packages can be loaded in the same Advene process, and be activated as needed (through the _Packages_ menu) to be interacted with.

Moreover, the Advene interface proposes multiple ways to handle packages globally, considering them as a corpus of multiple loaded analyses/media. Advene consider as a *corpus* the currently loaded packages, visible through the _Packages_ menu or through the menu _Corpus_ / _Corpus statistics_.

## Saving/loading corpuses

If you already have many Advene packages saved as .azp files in a directory or many directories, you can use the _Corpus_ / _Build corpus_ action to recursively look for all packages in a given directory, then select those that should be loaded (thus forming the corpus).

Once the correct set of packages is loaded, you can save them as a Corpus through _Corpus_ / _Save corpus_. It will ask for a filename, ending with _.apl_ (_Advene Package List_). This saved file only stores references to the different _.azp_ files, which means that the packages should not be moved across directories once referenced in a corpus (or the corpus should be updated too to reflect it). Note that saving a corpus file through _Corpus_ / _Save corpus_ saves both the _.apl_ file and also each individual package if it was modified.

Once the corpus is saved as a _.apl_ file, it can be loaded through _Corpus_ / _Load corpus_ or by accessing the last used corpuses in _Corpus_ / _Open recent corpuses_.

## Searching corpus annotations

The search icon in the top-right corner of the interface searches by default in annotations of the current package. You can right-click on the icon, select "Searched elements" and check the "Corpus annotations"  checkbox. The searched string will then be searched across all loaded packages.