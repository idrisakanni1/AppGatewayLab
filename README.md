<h1>Application Gateway Lab</h1>

 ### [YouTube Demonstration](https://youtu.be/7eJexJVCqJo)

<h2>Description</h2>
Designed and deployed a secure web application architecture using Azure Application Gateway to manage and route HTTP traffic at the application layer. Built the environment in the Azure Portal with an Azure VNet, deploying a backend Virtual Machine running IIS as the web server. Configured routing rules, backend pools, and health probes to ensure reliable traffic flow. Used MobaXterm for VM administration and troubleshooting. This project demonstrates hands-on experience with Azure networking, application delivery, and web infrastructure management.
<br />


<h2>Tools and Resources Used</h2>

- <b>Azure VM</b>
- <b>Azure VNet</b>
- <b>Application Gateway</b>
- <b>Web Server (IIS)</b>
- <b>Mobaxterm</b>

<h2>Environments Used </h2>

- <b>Azure Portal</b>

<h2>Lab walk-through:</h2>

<p align="center">

1.	Created Virtual Network with 2 subnets
<img width="975" height="247" alt="image" src="https://github.com/user-attachments/assets/86296fde-b249-4af4-9c96-ffceefaddc90" />




2.	Created 2 Windows Server OS Virtual machines
<img width="975" height="258" alt="image" src="https://github.com/user-attachments/assets/81d88579-4b39-4a7d-a45a-68ff452209f1" />




3.	Connected to both VMs via MobaXterm
<img width="975" height="595" alt="image" src="https://github.com/user-attachments/assets/72364065-683c-4971-9598-facf81b5bf68" />




4.	Installed Web Server (IIS) in both VMs
<img width="975" height="625" alt="image" src="https://github.com/user-attachments/assets/342889b6-fb77-4b1a-8209-b0c806c989e0" />
<img width="975" height="648" alt="image" src="https://github.com/user-attachments/assets/11d05499-60f3-4d58-9c36-10622dc40f5e" />

 



5.	Created a folder named “images” in the wwwroot folder inside the inetpub folder for VM1
<img width="975" height="334" alt="image" src="https://github.com/user-attachments/assets/e5df8a8b-54f8-447d-80ff-031ab6fba0d8" />




6.	Created html file and saved inside the images folder
<img width="975" height="308" alt="image" src="https://github.com/user-attachments/assets/0dd1d128-6e91-461e-9188-25f5663f94c9" />
<img width="975" height="319" alt="image" src="https://github.com/user-attachments/assets/79bca96e-7921-450b-8111-08481dbf2e7b" />

 


7.	Created a folder named “videos” in the wwwroot folder inside the inetpub folder for VM2, and also created html file and saved inside the videos folder
<img width="975" height="301" alt="image" src="https://github.com/user-attachments/assets/8910d6ae-7d56-4dd3-b5c2-1e8b9e6f78a4" />
<img width="975" height="370" alt="image" src="https://github.com/user-attachments/assets/4ddf6e08-527e-4fbc-9810-047f5673a79e" />


 



8.	Created and configured the Application Gateway 
<img width="975" height="386" alt="image" src="https://github.com/user-attachments/assets/ee70fe5e-9fa0-440f-a018-34fb3b99ef29" />
<img width="975" height="330" alt="image" src="https://github.com/user-attachments/assets/ccf646b0-289f-4cbe-a2cb-b11b70ba36fa" />
<img width="975" height="542" alt="image" src="https://github.com/user-attachments/assets/95e5607b-3b2c-4261-938f-838f92e48541" />
 
 
 




9.	Tested the Application Gateway and was able  to successfully connect
<img width="975" height="304" alt="image" src="https://github.com/user-attachments/assets/c3b2f7f7-f230-42a2-bff1-45ca00bac38c" />
<img width="975" height="308" alt="image" src="https://github.com/user-attachments/assets/b1ae161a-b20b-4a68-b904-1f29ba9e3cde" />
 
 
