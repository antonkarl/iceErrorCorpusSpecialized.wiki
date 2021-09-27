The Icelandic Specialized Error Corpora consists of the Icelandic L2 Error Corpus and the Icelandic Dyslexia Error Corpus.

The Icelandic L2 Error Corpus is a collection of texts in modern Icelandic written by learners of Icelandic as a second language. The Icelandic Dyslexia Error Corpus is a collection of texts in modern Icelandic written by native Icelandic speakers who have dyslexia. All texts in both corpora have been annotated for mistakes related to spelling, grammar, and other issues.

# Organization of the Icelandic L2 corpus

Each text is stored as an xml-file with names beginning either with rit- or verk-, which corresponds to long essays (more than 1000 words) and short essays (less than 1000 words) respectively. 

Amount of material:
* 76 essays with 14,926 revision spans and 21,842 categorized error instances.

A revision span represents one or more words which have been changed. One error code can be related to one or more revisions spans in some cases and a single revision span can also be tagged with more than one error code in some cases.

# Organization of the Icelandic Dyslexia corpus

Each text is stored as an xml-file with names beginning with texti-.

Amount of material:
* 26 texts with 3,352 revision spans and 5,730 categorized error instances.

A revision span represents one or more words which have been changed. One error code can be related to one or more revisions spans in some cases and a single revision span can also be tagged with more than one error code in some cases.

# Organization of the Icelandic Child Language corpus

Each text is stored as an xml-file with names consisting of the text's number within the corpus and the author's date of birth. As an example, a text titled _texti005-2008_ is no. 5 in the corpus, written by an author born in 2008.

Amount of material:
* 119 texts with 5,079 revision spans and 7,817 categorized error instances.

A revision span represents one or more words which have been changed. One error code can be related to one or more revisions spans in some cases and a single revision span can also be tagged with more than one error code in some cases.

# File format

The file format is a variation of the TEI xml format with error annotations contained in revision tags:

```<s n="26"><br>  
  <w>Örfá</w><br>  
  <w>dæmi</w><br>  
  <w>sem</w>  
  <w>veita</w>  
  <w>mér</w>  
  <w>hamingju</w>  
  <revision id="20">  
    <original><w>er</w></original>  
    <corrected><w>eru</w></corrected>  
      <errors>  
        <error xtype="agreement" eid="0" />  
      </errors>   
  </revision>   
  <w>tónlist</w>  
  <c>,</c>  
  <w>góður</w>   
  <w>félagsskapur</w>`    

Here a revision contains an original version of the text as well as a corrected version. 

