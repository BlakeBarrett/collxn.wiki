Welcome to the Collxn wiki!

The plan is to use the [OpenSea API](https://docs.opensea.io/reference/) directly from app wherever possible.   
The plan is also to take advantage of the Celo SDK and participate in the [Celo Make Crypto Mobile Hackathon](https://mobiledefi.devpost.com/).

**API Key has been requested from the Google Form here: https://docs.opensea.io/reference/request-an-api-key**  

--- 
Initial MVP research we can distill the feature set down to:

| Feature |  |
| --- | --- |
| Login*   <br>   • Login is only needed to identify the user's wallet and for sending/receiving and buying/selling assets. |   • Load User record<br>  • GET user ID<br>  • GET wallet balance<br> |
| List NFTs for a user | https://docs.opensea.io/reference/getting-assets |
| Load Collections for a user | https://docs.opensea.io/reference/retrieving-collections |
| Load individual/specific NFTs | https://docs.opensea.io/reference/retrieving-a-single-asset<br>  https://docs.opensea.io/reference/retrieving-a-single-contract |
| List NFT for Sale | https://docs.opensea.io/docs/opensea-initial-item-sale-tutorial |
| Buy / Sell NFT | Use the Celo [Dart SDK](https://pub.dev/packages/celodart) |
| Send / Receive coin | Celo SDK |


| Object Types | |
| --- | --- |
| Account | https://docs.opensea.io/reference/account-object |
| Asset | https://docs.opensea.io/reference/asset-object |

## Sample data
| Key | Value |
| --- | --- |
| userID | 0xb3532718af7218ec4ce2fe4d6b66283257f4b3f0 |
| assetContractAddress | 0x495f947276749ce646f68ac8c248420045cb7b5e |
| assetTokenId | 81110918036404122233458993428491379538347624814123393756341562125755476869130 |
| OpenSea Profile URL | https://opensea.io/0xb3532718af7218ec4ce2fe4d6b66283257f4b3f0 |
| OpenSea Asset URL | https://opensea.io/assets/0x495f947276749ce646f68ac8c248420045cb7b5e/81110918036404122233458993428491379538347624814123393756341562123556453613578 |