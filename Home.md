### Api - Order History (**mos-order-history-api**)
 
&nbsp;  
     
![Order History Api](https://github.com/user-attachments/assets/b129456a-3789-44ad-9fc3-62677bdab691) 

&nbsp;

The Order History Api provides functionality for order history data.

The endpoints available are:
 
* Get - **/order-history/{id}**, gets the book based on id.   

Security is via jwt token.

The Order History Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### Order History Microservice Database Design

<img src="https://github.com/user-attachments/assets/cc66ac76-b46f-4782-9f1c-3d4087703e99" width="60%"/> 
 
### Code

The code for **mos-order-history-api** can be found at [code](https://github.com/HammerheadShark666/mos-order-history-api)

