**Description**  
The demo deploys the MMEToken, Bill and Fund contract on a local Ganache instance and adds an energy provider to the bill contract. The energy provider can issue new bills to a specific address.

The demo script also generates a signed transaction with the trusted private key of the sensor to claim MMETokens on the MMEToken contract for reduced energy consumption.

On the webinterface the client can analyze his energy consumption and pay his bills. He can decide to use some of his MMEToken to pay for his bill or invest them into a fund. The money in the fund could be used to finance local clima-pro projects, optionally with a integrated voting system (not implemented).

**Usage**  
Run these commands
```sh
$ git clone https://github.com/maede97/MinusMinusEnergy.git
$ cd MinusMinusEnergy
$ npm install
$ npm test
$ npm start
```

**Information**
* **Ganache**  
Port: 7545  
Network ID: 5777  
Hostname: 127.0.0.1 - lo  
Number of Accounts: >=3  
Account 1: Contract Owner (subsidize eg. government)  
Account 2: Energy Provider (eg. EWZ)  
Account 3: Client  
* **Webserver**  
URL: http://localhost:3000
* **Metamask**  
Selected Account: Account 3