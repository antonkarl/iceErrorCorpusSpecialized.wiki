The Icelandic Error Corpus L2 contains a number of texts that are written by learners of Icelandic as a second language. The texts have been annotated for errors, such as spelling and grammar errors. 

# Organization of the corpus

Each text is stored as an xml-file with names beginning either with rit- or verk-, which corresponds to long essays (more than 1000 words) and short essays (less than 1000 words) respectively. 

Amount of material:
* 56 essays with 10697 revision spans and 15512 error codes.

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

