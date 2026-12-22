I’ve updated the AP, AR, and GL migration files. The AP and AR load files are complete, with a few outstanding items to resolve before everything can be loaded:

AP: 21 suppliers with open bills (~$4.4M, including Serta, Tempur-Pedic, Sealy, Simmons, and Stearns & Foster) are not in the supplier master. Their open items are in a separate file and can be loaded once those suppliers are added.

AR: 683 customers with older open balances are not in the customer master and need to be addressed before their balances can be loaded.

GL: To finalize the GL file, I need confirmation of the correct SAP G/L accounts for the following five legacy accounts:

* 1121 Vendor Rebates Rec – Adv: mapped to 0012543110, which is not in the SAP chart of accounts
* 1122 Vendor Rebates Rec – Volume: mapped to 0012543120, which is also not in the SAP chart of accounts
* 1137 Finance Rec. Truemed Clearing
* 1208 CashStar, Inc. (Meijer)
* 1209 Misc. Giftcard Giveaway

Could you please confirm the appropriate account mappings and advise on how we should proceed with the missing supplier and customer master records?