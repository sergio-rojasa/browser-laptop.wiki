What is the problem the requestor facing? 

While a user is viewing a pdf document if they press Ctrl + p then a print dialogue appears, instead of opening a new private tab.

What is the requestor trying to achieve?

While the user is viewing a pdf document when they press Ctrl + p, the browser should open a new private tab.

How to reproduce the problem?
  1. Run: npm run watch
  2. Run: npm run start
  3. In the browser url type: https://blogs.adobe.com/security/SampleSignedPDFDocument.pdf
  4. press ctrl + p
  5. Results: 
  
     The true result is it opens a print dialogue.

     The expected result is the browser should open a new private tab