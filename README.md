# comet.kaist.ac.kr

To install:
https://jekyllrb.com/docs/installation/macos/

To run the web server on your local machine:
```
bundle exec jekyll serve
```


# How to Update

* `_data/members.yml` - COMET member profiles
* `_data/pub_non_comet.yml` - If any COMET member has publications before joining COMET, they will not appear in the publications page. But those publications can appear in the member profiles. This yml file is for such cases.

* Publication entries and `_data/publication_tags.json` are updated by Dr. Kwon's
  CV update automatically. Edit paper assignments and the authoritative
  `publication_tags.json` in the CV repository, not these synchronized copies.
  `publications/publications.html` renders the topic buttons from the registry;
  `lib/publication-filter.js` matches each button's identifier to publication
  class tokens. New topics and label changes require no template or JavaScript
  edits. The CV update validates tags before publishing and copies the registry
  together with the publication HTML and CSS.


# Deployment

* (2025-12-19) 현재 실제 웹사이트 https://comet.kaist.ac.kr 은 https://www.netlify.com 을 통해 deploy 되고 있음.
