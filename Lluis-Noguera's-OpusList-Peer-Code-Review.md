<table>
  <tr>
   <td>Test Case #1
   </td>
   <td>Clone and Build
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Build the project. Clone the github repository to a local folder. Open the project in NetBeans. Clean and Build.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>BUILD SUCCESSFUL
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>BUILD SUCCESSFUL
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #2
   </td>
   <td>Read
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Load the data from obres.json and show them in the UI.
<p>
The JList is a JList&lt;Obra>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>The data of every obra is shown in a line of the JList.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>The data of every obra is shown in a line of the JList.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #3
   </td>
   <td>Insert with image.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>There’s a error dialog that says the register code already exists although it isn’t.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td>Yes/<strong><span style="text-decoration:underline;">NO</span></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #4
   </td>
   <td>Insert without image.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>There’s a error dialog that says the register code already exists although it isn’t.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td>Yes/<strong><span style="text-decoration:underline;">NO</span></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #5
   </td>
   <td>Launch Update dialog with double click.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>In the main view, double click an item.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #6
   </td>
   <td>Launch Update dialog from menu and search an item.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Launch Update dialog. Insert a valid registre number in the search TextField.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #7
   </td>
   <td>Launch Update dialog from menu and search an item.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>An info message appears.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>There’s no info message, it catches NullPointerException.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td>Yes/<strong><span style="text-decoration:underline;">NO</span></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #8
   </td>
   <td>Test Update.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>From the Update dialog with valid data, modify any info. Click Update. Click Save.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #9
   </td>
   <td>Test Delete.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Open the delete dialog. Select an Obra from the ComboBox. 
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td> A ComboBox&lt;Obra> shows all the obras. 
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td> A ComboBox&lt;Obra> shows all the obras. 
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #10
   </td>
   <td>Test Delete button.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>With a selected Obra, press Delete. Press Save.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td><strong><span style="text-decoration:underline;">Yes</span></strong>/NO
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #11
   </td>
   <td>Test Close without saving.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Close the app without saving.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>When going to close, there’s a save dialog telling the user that he has unsaved changes and if he wants to save them.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>Nothing happens. The button Save is just for the looks, it already saves the changes when they’re done.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td>Yes/<strong><span style="text-decoration:underline;">NO</span></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Test Case #12
   </td>
   <td>Test visualization of the image.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>You can see the images of every art while sorting on the JList.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Expected output
   </td>
   <td>Visualize the image of the art selected.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Actual output
   </td>
   <td>Nothing happens.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pass
   </td>
   <td>Yes/<strong><span style="text-decoration:underline;">NO</span></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>

