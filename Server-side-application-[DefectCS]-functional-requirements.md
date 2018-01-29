Server side application broad functions are, <br>
1. Setting up master data <br>
2. Providing APIs for the mobile application <br>
3. Providing APIs for the BOT <br>


Master data setup <br>
=================<br>

1. Planning data set up (Usually a fortnight plan)<br>
Plan file is the planned styles and there quantities taken from the Fast React system <br>
2. Style data set up <br>
For the team member to enter defect information of a particular piece of a particular style, team member need to have the style image and buttons created for each area in that style in the mobile application. For this feature style image need to be uploaded and area names in that style need to be entered into the system. <br>
3. Adding defect types to the system <br>
These defect types will be shown to the team member under each area to select. <br>
4. Adding tabs to the system <br>
Tabs need to be added with the imei number <br>
5. Adding team members <br>
6. Setting up tab-machine allocation <br>
Under one tab there will be multiple machines and need to setup tab-machine allocation <br>

APIs for the mobile application <br>
===============================<br>

APIs are provided for the mobile application for following requests <br>

Initial requests <br>
 1. Get Tab-Machine allocation <br>
 2. Update firebase token <br>
 3. Team member login verification <br>
 4. Get planning data for allocated machines for a tab [plan status='ongoing' or next 'incomplete'] <br>
 5. Get style data needed (Image and area list) <br>
 6. Get defect types <br>

Adding defects <br>
 7. Add defects and update knitted/rework/reject quantities <br>
 8. Get planning data (When a plan is finished) and change plan status <br>

QC editing added defects <br>
 9. Get added defects <br>
 10. Edit defects and update knitted/rework/reject quantities <br>

APIs for the BOT <br>
================ <br>
 1. Add piece out information <br>











