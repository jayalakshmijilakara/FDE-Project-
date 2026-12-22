# Ingesting data 

- Download the dataset from 'data\source\data.txt'
- Pull Docker Image and Run - 
docker pull mcr.microsoft.com/mssql/server:2025-latest
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong@Pass123" -p 1433:1433 --name sqlserver2025 -d mcr.microsoft.com/mssql/server:2025-latest

- Create an EC2 instance > Docker container > mcr.microsoft.com/mssql/server:2022-latest

- Activate conda env 
conda create --name FDE python=3.10
conda activate FDE

- install the req > pip install -r requirements.txt

- 