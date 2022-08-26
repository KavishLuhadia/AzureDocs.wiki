Creating the third-party [DNN app as an Azure](https://www.andrewhoefling.com/Blog/Post/dnn-as-an-azure-web-app) is a four-step process, as outlined below.

Step 1. ** Azure SQL database**
Search and open the Azure SQL service. You have to create a SQL database with the following configuration

<img width="1285" alt="Screenshot 2022-08-26 at 06 57 09" src="https://user-images.githubusercontent.com/17949884/186837336-513b321e-62fe-4bb0-9212-82c165c66381.png">

<img width="849" alt="Screenshot 2022-08-26 at 07 31 56" src="https://user-images.githubusercontent.com/17949884/186837449-7e7e339e-4e03-47f8-b7ce-649d113b698b.png">

<img width="1285" alt="Screenshot 2022-08-26 at 06 59 07" src="https://user-images.githubusercontent.com/17949884/186837589-5ac78c7b-7cb9-4044-8384-2f0c22075f92.png">

<img width="1136" alt="Screenshot 2022-08-26 at 07 01 05" src="https://user-images.githubusercontent.com/17949884/186837834-69e090dd-1fdd-4b6f-b3c6-f7f9cdbcb5af.png">

<img width="1136" alt="Screenshot 2022-08-26 at 07 01 44" src="https://user-images.githubusercontent.com/17949884/186837885-75607b48-5063-4b4c-a147-8c6a4096956a.png">

Step 2. **Azure Web App**
Search and create an instance of Web App with the configuration defined in the screenshot below.

<img width="1136" alt="Screenshot 2022-08-26 at 07 05 53" src="https://user-images.githubusercontent.com/17949884/186837934-09cf40f8-a117-4512-b85f-4b9a2bc9b424.png">


<img width="1136" alt="Screenshot 2022-08-26 at 07 06 04" src="https://user-images.githubusercontent.com/17949884/186837996-85cfe189-0dbc-41fb-a040-81e0dfa0a3aa.png">

Step 3. **Deploy DNN Platform to Web App**
Once your Web App instance is deployed, the next step is to transfer the DNN application files to the Web App.

This file transfer can be done using any file-transfer tools, such as [Filezila](https://filezilla-project.org/). The Cloud Lab in the classroom already has Filezila installed. You will do these steps to transfer the DNN application files:

Download the DNN application files from the official [DNN Github repository](https://github.com/dnnsoftware/Dnn.Platform/releases/tag/v9.10.2) to the Cloud Lab/local machine. If you are working in the Cloud Lab machine, you can Google the keyword "DNN Github" and go the to Releases section.

After downloading, extract the files, as shown in the snapshot below.
<img width="1136" alt="Screenshot 2022-08-26 at 07 08 19" src="https://user-images.githubusercontent.com/17949884/186838374-59b64ab7-8428-4543-98bb-a7e96cac5007.png">

<img width="1227" alt="Screenshot 2022-08-26 at 07 21 07" src="https://user-images.githubusercontent.com/17949884/186838554-34da55a0-ff5b-4f0b-805c-21e5db9f5d84.png">

