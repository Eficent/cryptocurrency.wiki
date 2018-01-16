This project intends to implement cryptocurrency support for OCA.

Accounting background
=====================
* Cryptocurrencies are considered as property from a taxation standpoint. 
* This means that every time that you receive or send cryptocurrencies, you are incurring into a taxable transaction, and will need to report on the gain/loss resulting from the receipt/issue of the cryptocurrency. 
* Cryptocurrencies are also currencies, used in the exchange of goods and services between entities.
* When you receive cryptocurrencies (in exchange for goods delivered, service rendered or because you mined it), that translates into taxable income to the recipient. The valuation should be based on the marked value at the time of receipt, and it can be provided by a third party (e.g. the exchange platform) or needs to be identified by you somehow.
* You have to retain the cost of the crytptocurrency for as long as you keep it.
* When you pay out cryptocurrencies (in exchange for goods or services purchased, or if you exchanged with another crypto or normal currency) this constitutes again a taxable transaction. In that case the gain/loss is computed as the difference between the cost of the cryptocurrency that you pay with, and the valuation of what you receive back, valued at your operating normal currency.
* For example, if I buy 1 chair valued at $2 with 1 crypto that cost me $1, by gain is $1.
* So, every time that I pay out with crypto, I need to value in terms of the reportable company currency what I receive back in exchange.
* I understand that if you purchase something that is advertised in normal currency, and pay with crypto, the sale price is determined as advertised. 
* If you purchase something that is advertised in crypto the sale price would be determined as fair market value at the time of the exchange.

Implications in OCA
===================
* You need to create cryptocurrencies as a normal currency (`res.currency`)
* Yo