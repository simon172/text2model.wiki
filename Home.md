# Background

The original implementation was done in the context of the master thesis of Fabian Friedrich. The corresponding publication "Process Model Generation from Natural Language Text" as well as the complete master thesis is available at http://frapu.de/teaching.html. The orginal source is also availabe on GitHub at https://github.com/FabianFriedrich/Text2Process. The implementation is strongly interconnected with an outdated inubit Process Modeler Version (which is not available anymore). Against that background, researchers from the Institute for Information System (IWi) at the German Research Center for Artificial Intelligence (DFKI) took the code and replaced that "external" code parts by own implementations. Furthermore, we added the possibility to generate EPCs instead of BPMNs only. Additionally we added a command line interface and improved the signal words. The current version is still a research prototype (which is in fact optimized for generating EPCs), however it performs promising in different application scenarios. Detailed evaluations are coming soon.

# Publications

* Master Thesis of Fabian Friedrich: http://frapu.de/teaching.html
* Friedrich, F.; Mendling, J.; Puhlmann, F: Process Model Generation from Natural Language Text, In: Caise 2011: http://link.springer.com/chapter/10.1007%2F978-3-642-21640-4_36#page-1
* Riefer, M.; Ternis, S.; Thaler, T.: Mining Process Models from Natural Language Text: A State-of-the-Art Analysis, In: MKWI 2016, tbp.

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

# Contact

M. Sc. Tom Thaler

Institut für Wirtschaftsinformatik (IWi)  
at the German Research Center for Artificial Intelligence (DFKI)  
Campus D3 2  
D-66123 Saarbrücken  
Germany

E-Mail: tom.thaler@dfki.de  
Web: www.tom-thaler.de