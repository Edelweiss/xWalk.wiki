Run xWalk

* update [idp.data](https://github.com/papyri/idp.data) branches `master` and `xwalk`
* place latest HGV FileMaker dump into import directory (e.g. `~/projects/xWalk/data/HGV.xml`)
* run conversion script `xWalk.py [modified|new]`
  * updates list of all HGV ids currently known to idp.data (`java -Xms512m -Xmx1536m net.sf.saxon.Query -q:xql/getHgvId.xql > data/hgvId.xml`)
  * updates list of all place ref URIs currently used by HGV (`java -Xms512m -Xmx1536m net.sf.saxon.Query -q:xql/getPlaceRef.xql > data/placeRef.xml`)
  * produces ca. 60 split files and 60 intermediate files (numbered from HGV1.xml to HGV66.xml plus one duplicates.xml)
  * does the conversion for both new and modified files by default
* push new and modified contents of idp.data folder `HGV_meta_EpiDoc` to github