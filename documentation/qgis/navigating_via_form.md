# Navigating GeoPackage Tables via Forms


>The GeoPackage format is based on a relational database, where information is organized into tables linked through structured relationships. In this context, a parent–child relationship represents the connection between a main table (parent) and a related table (child), defined through a primary key in the parent table and a foreign key in the child table. This mechanism ensures data consistency, allows hierarchical structures to be represented, and facilitates navigation across related records.

The parent–child relationship is fundamental for modeling complex data in an organized, scalable way and in accordance with the principles of the relational database model

You can explore the GeoPackage tables using [forms](./custom_form.md). 
## Parent‑to‑Child Navigation
<p>
  <a href="../assets/nav_form_01.webp" target="_blank">
    <img src="../assets/nav_form_01.webp"
         alt="Fig.1" align="left" width="500">
  </a>
The relationships defined between the tables enable the display of subforms for related records: to show them, <strong>expand</strong>  the corresponding section by clicking the icon ①.<br>
Navigation can proceed through additional related layers by further expanding the nested forms ②.<br>
<br>
When there are many relationships and the available screen space is limited (depending on your monitor's resolution), some content may not be fully displayed ③. <br>
<br>
In these cases, it is recommended to:<br>
Collapse unnecessary sections ④ to free up vertical space.<br>
Reduce the width of the left panel (the one showing the list of records) by dragging the divider ⑤, thus reclaiming horizontal space and improving field readability.<br>
<br>
To improve navigation between related records, a set of custom buttons ⑥ has been added to selected forms. These buttons allow users to directly open the form of the related child record without manually browsing through nested subforms.
<br>
This functionality is particularly useful when working with complex relationships, as it provides faster access to the associated records and reduces the number of clicks required to navigate through the data structure.
<br>
Custom navigation buttons have been implemented for:<br>
<br>
<strong>Soil Plot</strong> → open the related Soil Plot record;<br>
<strong>Soil Profile</strong> → open the related Soil Profile record;<br>
<strong>Profile Element</strong> → open the related Profile Element record.<br>
<br>
By using these buttons, users can quickly move between connected features while maintaining the context of the current record, making data exploration and editing significantly more efficient.
</p>
<br clear="all"><br>

<p>
  <a href="../assets/warning.webp" target="_blank">
    <img src="../assets/warning.webp.webp"
         alt="Fig.1" align="left" width="500">
  </a>
When clicking the Open the Form of the Related Child button, QGIS may display the security warning shown below.<br>   
This happens because the project contains embedded Python scripts used to open custom forms. For security reasons, QGIS requires confirmation before executing any embedded code. <br>
  <br>
If you trust the source of the project, click <strong>Always Trust</strong>. QGIS will remember your decision and the warning will no longer be displayed for this project. <br>
</p>
<br clear="all"><br>




## Child‑to‑Parent Navigation
<p>
  <a href="../assets/nav_form_02.webp" target="_blank">
    <img src="../assets/nav_form_02.webp"
         alt="Fig.1" align="left" width="500">
  </a>
Navigation to the parent record is performed through the button ⑦ associated with the foreign key field. <br>
<br>  
Clicking it opens the form ⑧  of the corresponding record.
</p>
<br clear="all"><br>

>[!TIP]
> To open the customized forms, go to the **Layers** panel, right‑click the desired layer, and choose **Open Attribute Table** from the context menu.
