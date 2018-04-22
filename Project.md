Welcome to the webdev-Li-Fengxiang wiki!

Prior to login a different account, please make sure you choose the right user type in the top left corner.
We added 6 products in advance and as a seller you can add as many as products you want. as a customer, you can buy any product you like. If the image can not show, please refresh the page.

### problem statement：
Have you ever find you need an online shop to buy your favorite plates without driving out? Or have you ever want to sell your plates which are really awesome? Our project created an online shop website which only sells plates! if you want to search some plates, come here and register, you'll find all the plates you like.   
### domain objects:
User, Seller, Admin (Create, Update, Read, Delete)
### potential human users
All the users who want to buy plates, and all the users who want to sell plates online.
### goals  
Buy or sell plates online.
relations  with other users: Sellers create their products and Customer buy the products. Admin manage all of these.
relations with domain objects:
relations with other domain objects:
### User Roles:   
Seller, Customer, Admin  
### Admin   
Username: admin1, Password: admin1 
### User
Username: iii1, password: iii1
### Seller
Username: uuuu, Password: uuuu
(we didn't create any product here, you can create any by yourself if you like!)
###  high level description  
1. Our Project realized an online shop, which sales plates. 
2. Our website includes three roles totally, which are admin, seller and customer.
3. Customer can register and login in our website, customer can browse products in this shop, and if the customer like any products she/he can add it to his own cart and then checkout. Customer can also see the details of the product in an individual page if he want to. Also, in customer's cart page, customer can edit his cart.
4. Seller can register and login in our website. Every seller can create his/her own product every seller has a product list. Seller can also update his products if the seller think he need to update something (title, description, image, price and so on).
5. Admin can see every products and sellers and customers. Admin also has the privilege to delete any product and seller or customer.
5. This website also use Facebook API to get customer login. If someone doesn't want to register, he can use his Facebook account to login in directly without agreement of the users(customer and seller).
6. Our website also has a search function, which can help customer search any product he want.(in the category page)
### Database:  
Use MongoDB and Mongoose to store all datas including user’s information(admin and general user) and their corresponding reviews.
### Authentication:
We use passportJS to secure the password  
### WebApp is deployed at:  
https://webdevprojectfx.herokuapp.com/