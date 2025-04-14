## Step to reproduce

- Create an account on https://staging.visionstrust.com/
- Update your current connector:
  - Fetch and merge your connector with the 1.9.0-beta.2 version from this [branch](https://github.com/VisionsOfficial/ptx-connector)
  - Delete the `configuration` collection from your connector database
  - Update the config.json with the following config.json
  ```json
  {
    "consentUri": "https://staging.consent.visionstrust.com/v1/",
    "contractUri": "https://staging.contract.visionstrust.com/",
    "endpoint": "your-connector-endpoint",
    "secretKey": "your-secret-from-staging.visionstrust.com",
    "serviceKey": "your-service-from-staging.visionstrust.com",
    "catalogUri": "https://staging.api.visionstrust.com/v1/"
  }
    
    ```
  - Restart your connector
- Or create a new one:
  - Clone the connector 1.9.0-beta.2 [repository](https://github.com/VisionsOfficial/ptx-connector)
  - `cp .env.sample .env`
  ```dotenv
    NODE_ENV=production
    PORT=3000
    SESSION_SECRET=abc
    SESSION_COOKIE_EXPIRATION=24000
    #mongodb:27017 if the connecto is run by using the docker-compose file
    MONGO_URI=mongodb://mongodb:27017/dataspace-connector
    CURATOR=https://visionspol.eu
    MAINTAINER=https://visionspol.eu
    # Logs
    WINSTON_LOGS_MAX_FILES=14d
    WINSTON_LOGS_MAX_SIZE=20m
  ```
  - `cp /src/config.sample.json src/config.json`
  ```json
  {
    "consentUri": "https://staging.consent.visionstrust.com/v1/",
    "contractUri": "https://staging.contract.visionstrust.com/",
    "endpoint": "your-connector-endpoint",
    "secretKey": "your-secret-from-staging.visionstrust.com",
    "serviceKey": "your-service-from-staging.visionstrust.com",
    "catalogUri": "https://staging.api.visionstrust.com/v1/"
  }
    
    ```
  - Run the connector
- Go to the `Tech Space` menu on [staging.visionstrust.com](https://staging.visionstrust.com/dashboard/tech) and ping your connector, a green snackbar will being displayed with the sentence `Connector with version 1.9.0-beta.2 pinged successfully`
- Create your data / services resource
- Create offers
- Create project / join existing project
- Create service chain
- Trigger exchanges by using the serviceChainId found in the contract or on Visionstrust
```bash
#example
curl -X POST http://your-connector-url/exchange \
  -H "Content-Type: application/json" \
  -d '{
    "contract": "https://staging.contract.visionstrust.com/contracts/:id",
    "serviceChainId": "serviceChainId"
  }'
```

## Information:
- if any card are requested for payment purpose you can use the stripe test card `4242 4242 4242 4242`
- the following participants are used for test purpose and have a running 1.9.0-beta.2 connector:
  - Test-DataProvider: https://visions-connector-staging-dp-d32e6f021cba.herokuapp.com/
  - Test-DataUser: https://visions-connector-staging-dc-7626ed4cd953.herokuapp.com/
  - TestInfra: https://pdc-infra-5738d12d1ff3.herokuapp.com/