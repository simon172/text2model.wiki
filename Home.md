# Demo Application in the RefMod-Miner as a Service

A demo of the application is available within the RefMod-Miner as a
Service. It is publicly available at
[http://rmm.dfki.de](http://rmm.dfki.de). To try, please proceed as follows:
- click "Workspace"
- check "Process Model Mining" in the right nav bar
- choose "Text to EPC Miner"
- Enter your textual process description and click "Run"
- wait a few second (perhaps minutes depending on the text length) an
refresh the page. Then the model representation of your process is being
displayed.

# Syntax / signal words

The following signal words create an XOR-split:
- if
- whether
- in case of
- in the case of
- in case
- for the case
- whereas
- otherwise
- optionally

The following signal words create an AND-split:
- while
- meanwhile
- in parallel
- concurrently
- meantime
- in the meantime


The following signal words allow to continue a path:
- then
- after
- afterwards
- subsequently
- based on this
- thus


# How to run the code

It is necessary to change the dictionary_path inside file_properties.xml to the location of the /WordNet/WordNet-3.0/dict folder
