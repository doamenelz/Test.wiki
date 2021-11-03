Welcome to the Test wiki!

Overview
 
The Web Catalog is a repository of Products, Dealers & Collision Centres related data in Sitecore with content authoring capabilities created to serve the Honda websites. It is structured as a hierarchical tree of data templates and children and will be split by Brands, where each Brand will have its own tree; at the moment, the Web Catalog has only been implemented for the Acura brand, however, the templates have been designed to share common base templates (where possible) between brands.

The Web Catalog was created to augment the data supplied by the Honda's Source Of Truth (SOT) with the needed marketing-related Model data for the Honda sites (Auto, and MCPE); the target state will eventually involve one-way sync of essential information between Honda's SOT APIs and the Sitecore platform. At the moment, the Web Catalog along with the current state APIs will serve as the primary sources for Model related data, with the current state APIs set to be decommissioned when Honda's SOT APIs are ready. 

Scope
The current scope of the Web Catalog is limited to the Honda Products below; future implementation will include Dealers & Collision Centres
Acura Autos
Honda Autos
Power Equipment
Marine
Engines
Motorcycle
ATV/SXS

***

***



Viewpoints

* The Web Catalog has two main viewpoints:
* The Content View (.sitecore/Content/Web Catalog)
* This view is made available to the Honda Content Editors and is used to create the data needed for the components/sub-apps for the brands.
* The data in this view will be managed largely by the content editors, however, there will be some serialized branches in the hierarchy that will be managed exclusively by the Sitecore developers. 
* Items within this hierarchy will adhere to the existing Content Publishing workflows, and Governance rules defined by Honda.




The Developer View (.sitecore/Templates/Features/Web Catalog):
This view is exclusive to the Sitecore development team, or users with elevated privileges
It consists of the data templates, and configurations required to create the branches/items in the Content View. 
More information can be found here



The Content Branch Structure

The Content View is made up of two(2) main sections - Models, and Lookup Tables; these sections 

Models section
This branch of the Web Catalog houses all Model Items relevant to the relative brand; it is serialized by the Sitecore development team and automatically created for each brand before launch. It is important to note that the Models item should not be renamed, updated or deleted by a non-admin user as there is a downstream impact to unauthorized changes made to this item. 

Creating items within the Models branch
The Models item also serves as a vanity layer that enables content editor add brand models to the Web Catalog e.g., ILX, MDX, Civic Sedan etc. To create a model (e.g.TLX) or any item within the Models section, the content editor should use the insert-options configured to the parent item at the branch level in the hierarchy; the insertable items are preconfigured by data-template and only permit creation of the appropriate Sitecore items relevant to the level in the branch hierarchy.



An image showing a typical content tree structure for a created Model (e.g. TLX)
 


Model:
A Model is the second highest level of a vehicle, the highest level being the Family; a Family is a concept defined by Honda SOT to group common models into context types. An example of a family is Civic; the Civic family has members like the Civic_Sedan, Civic_Hatchback, Civic_Type R etc; Accord is also an example of Family within the Honda SOT context.
Note: For the purpose of the Web Catalog in the Auto sites, Family will not have a dedicated layer within the Web Catalog hierarchy.
Acura vehicles also have the concept of Family in Honda's SOT but it is often considered a vanity grouping.

The Model level in the branch hierarchy hosts all the properties that are common across all vehicle years of the same type of Model e.g. TLX; it also serves as the parent level to other level in the Model's content tree. 
​
Properties:
Name: This is a textual representation of the Model's name e.g., TLX. 
Default Year: This represents the default year of the model; this is often the latest year of that Model however, there could be instances when an older year is selected as the default year. The default year is used across the site in scenarios where a model year needs to be selected automatically when an applicable component is used, or for certain API calls. 
Name Badge: This property is a image-type representation of the Model's name; it used in components where an Icon-style name of the model is required visually e.g., Model Card, Model Navigation. 










​


Do not delete
It is important to note that

References:
