# Lowpoly
Garden centre management system.

## Features
* Full CRUD operations
* Live filter products by name or price
* 3d models of products using react-three/fiber
* Custom styling powered by TailwindCSS

## Installation
Clone the repo into a directory of your choice and execute the following commands:
```
npm i
npm run build
cd backend
npm i
node index.js
```
The application should now be accessible on http://localhost:4000/

## Use
On first use the application should show the products list, populated with demo items.
![Screenshot of product list](https://github.com/petercoyne/g00266507-mern/raw/master/public/wiki-images/list.png)

The "Add New Product" button on the top navbar can be used to add a new product. The product image dropdown is populated dynamically based on 3d model files available in the filesystem. Add custom models to the `static/3d` directory.
![Screenshot of add product](https://github.com/petercoyne/g00266507-mern/raw/master/public/wiki-images/add.png)

The filter bar can be used to filter items based on name or price. Each item in the list can be edited or deleted using the action icons to the right.

![Screenshot of product filter](https://github.com/petercoyne/g00266507-mern/raw/master/public/wiki-images/filter.png)

When editing a product, the 3d model can be inspected to the right. Click save changes when you are satisfied with your edits.
![Screenshot of product list](https://github.com/petercoyne/g00266507-mern/raw/master/public/wiki-images/edit.png)