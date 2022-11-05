##  [Update] Este fluxo foi removido da aplicação para consultar diretamente na blockchain.

1. Abrir página de um NFT no OpenSea.
>  https://opensea.io/assets/ethereum/0x394e3d3044fc89fcdd966d3cb35ac0b32b0cda91/9626
2. Obter da Url o endereço do smart contract e o tokenId.
3. Chamar a API do OpenSea na forma:
`GET https://api.opensea.io/asset/{{address}}/{{tokenId}}`
> `GET https://api.opensea.io/asset/0x394e3d3044fc89fcdd966d3cb35ac0b32b0cda91/9626`
4. Analisar campos relevantes nos metadados obtidos.
![image](https://user-images.githubusercontent.com/59925225/194683318-72634255-e47e-4a54-8a9e-f96d37f3dd6e.png)



