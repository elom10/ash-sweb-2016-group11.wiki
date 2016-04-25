The equipment interface shows a tabular representation of every equipment and its relating data entered in the database. The heading of the table include; equipment serial number, equipment name, quantity, lab number, edit and delete. The first four represent the attributes of an equipment while the edit and delete are referential links. When the edit link is clicked, it takes the user to the edit equipment interface and the delete link automatically deletes the corresponding row of data. At the bottom part of the interface is an add equipment referential link. When it is clicked, it takes the user to the add equipment interface.

Add equipment Ajax
The add equipment now uses ajax and as a result, when the user fills the form and clicks on add, the browser will send information to the ajax page using the URL. When the data is processed into the database, it shows a pop up notification on the interface to alert the user of whether it was successful or not.

 Search Equipment Ajax:
This search equipment page allows users(administrators) to search for various equipment by entering the name of the equipment and clicking on the search button.  The request is then sent to the database so that the information can be retrieved. Once the database finish processing it will display confirmation result in the form of a pop up notification on the interface to alert the user of whether it was successful or not.

Delete equipment Ajax:
The delete equipment page now uses the ajax page to remove equipment deleted from the interface. Once the delete equipment link, which is placed right next to the row of equipment data on the equipment list interface is clicked, it deletes the row of data that exists about the equipment. The user will see a pop up notification confirming the whether deletion of the equipment.

