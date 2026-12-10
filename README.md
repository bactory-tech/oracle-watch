# oracle-watch

DeFi protocols, lending markets and AI agents on Base trust Chainlink prices. When a feed stops updating, or the Base sequencer goes
down, a protocol that does not check can liquidate, mint or trade on an old price. This repo checks every feed every hour and
publishes the result below, in [`data/status.json`](data/status.json) and in [`data/history.csv`](data/history.csv).

Built by [Bactory](https://bactory.tech), whose [AgentGuard](https://github.com/bactory-tech/bactory) refuses any agent action
when the price is not fresh. [GitHub](https://github.com/bactory-tech) · [X](https://x.com/bactorydottech)

## Live report

<!-- report:start -->
**Last check:** 2026-12-10 09:26 UTC · block [68522115](https://basescan.org/block/68522115) · 196 feeds

**Base sequencer:** 🟢 up since 2026-06-26 (166d 16h)

| 🟢 ok | ⏸️ paused | 🟡 late | 🔴 stale | ⚠️ invalid | ⚠️ error |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 196 |

### Needs attention

| Feed | Status | Age | Heartbeat | Note |
| --- | --- | ---: | ---: | --- |
| [AAVE / USD](https://basescan.org/address/0x65B5d02E1Fff839b8B67Fa26F8540e5f11454316) | ⚠️ error | — | 1d 0h | read failed |
| [AAVE / USD](https://basescan.org/address/0x3d6774EF702A10b20FCa8Ed40FC022f7E4938e07) | ⚠️ error | — | 1d 0h | read failed |
| [AAVE Network Emergency Count (Base)](https://basescan.org/address/0xd9c5B59A913d75AC44EB51b7E0F3f5B58816ECAc) | ⚠️ error | — | 1d 0h | read failed |
| [ADA / USD](https://basescan.org/address/0x5299a0e1e79BaebA0EAB96C10727DF35489aAA38) | ⚠️ error | — | 1d 0h | read failed |
| [ADA / USD](https://basescan.org/address/0xf4DF589BeAbE63fEF977c73b9150BD2bdA1e346C) | ⚠️ error | — | 1d 0h | read failed |
| [AERO / USD](https://basescan.org/address/0x4EC5970fC728C5f65ba413992CD5fF6FD70fcfF0) | ⚠️ error | — | 1d 0h | read failed |
| [AMP / USD](https://basescan.org/address/0x1688e4B274a4CC9fD398EbA6Ae4dfb6528A9D2bc) | ⚠️ error | — | 1d 0h | read failed |
| [APT / USD](https://basescan.org/address/0x88a98431C25329AA422B21D147c1518b34dD36F4) | ⚠️ error | — | 1d 0h | read failed |
| [APXUSD / USD Exchange Rate](https://basescan.org/address/0x2B5f2D558BEb94d2FE5D97f53b564B5e17715c39) | ⚠️ error | — | 1d 0h | read failed |
| [ARKB Reserves](https://basescan.org/address/0xB366E8Efb9661323ff477CedF70f55F897D6cFeA) | ⚠️ error | — | 1d 0h | read failed |
| [ARS / USD](https://basescan.org/address/0xaf992a6ad37b4878cF9c31f082B178860e268cE3) | ⚠️ error | — | 1d 0h | read failed |
| [ARSx Proof of Reserves](https://basescan.org/address/0x4F2fe331C8EB0fb8A84A4d893C87Cf28A36Ab093) | ⚠️ error | — | 1d 0h | read failed |
| [AUD / USD](https://basescan.org/address/0x46e51B8cA41d709928EdA9Ae43e42193E6CDf229) | ⚠️ error | — | 1d 0h | read failed |
| [AVAX / USD](https://basescan.org/address/0xE70f2D34Fd04046aaEC26a198A35dD8F2dF5cd92) | ⚠️ error | — | 1d 0h | read failed |
| [AVNT / USD](https://basescan.org/address/0x50997b806B574501cC34a2a6d845e4dc1Bd9Aa8c) | ⚠️ error | — | 1d 0h | read failed |
| [AXL / USD](https://basescan.org/address/0x676C4C6C31D97A5581D3204C04A8125B350E2F9D) | ⚠️ error | — | 1d 0h | read failed |
| [BNB / USD](https://basescan.org/address/0x4b7836916781CAAfbb7Bd1E5FDd20ED544B453b1) | ⚠️ error | — | 1d 0h | read failed |
| [BRL / USD](https://basescan.org/address/0x0b0E64c05083FdF9ED7C5D3d8262c4216eFc9394) | ⚠️ error | — | 1h 0m | read failed |
| [BTC / USD](https://basescan.org/address/0x32F587986D3fb47601157c19615d568BeD0BCabc) | ⚠️ error | — | 20m | read failed |
| [BTC / USD](https://basescan.org/address/0xC01502b887D09B0f329981764268fC32a94cB453) | ⚠️ error | — | 20m | read failed |
| [BTC / USD](https://basescan.org/address/0x8D9e0911A532e2a3C005667B475E6F9742355f2b) | ⚠️ error | — | 20m | read failed |
| [CAD / USD](https://basescan.org/address/0xA840145F87572E82519d578b1F36340368a25D5d) | ⚠️ error | — | 1h 0m | read failed |
| [cbBTC / USD](https://basescan.org/address/0x07DA0E54543a844a80ABE69c8A12F22B3aA59f9D) | ⚠️ error | — | 20m | read failed |
| [CBBTC / USD](https://basescan.org/address/0x10509b4053385b49145Fab2D6B1c58e96Eac5b79) | ⚠️ error | — | 1d 0h | read failed |
| [cbBTC Reserves](https://basescan.org/address/0x0F8E057D1D7b282EF968D26E9cB432617dF52519) | ⚠️ error | — | 1d 0h | read failed |
| [CBDOGE / USD](https://basescan.org/address/0x95051De9Db5Cac61682f64505006f2991dEaB3c2) | ⚠️ error | — | 1d 0h | read failed |
| [CBETH / ETH](https://basescan.org/address/0x806b4Ac04501c29769051e42783cF04dCE41440b) | ⚠️ error | — | 1d 0h | read failed |
| [CBETH / USD](https://basescan.org/address/0xd7818272B9e248357d13057AAb0B417aF31E817d) | ⚠️ error | — | 20m | read failed |
| [cbETH-ETH Exchange Rate](https://basescan.org/address/0x868a501e68F3D1E89CfC0D22F6b22E8dabce5F04) | ⚠️ error | — | 1d 0h | read failed |
| [CBXRP / USD](https://basescan.org/address/0xEEe1a9D5A0C36d99972C057Cb959267e88Ab9160) | ⚠️ error | — | 1d 0h | read failed |
| [ccUSDC / USDC Exchange Rate](https://basescan.org/address/0x1Bb54D3d4edBB52B83BC89Da5B176Facc90D46bc) | ⚠️ error | — | 1d 0h | read failed |
| [CHF / USD](https://basescan.org/address/0x3A1d6444fb6a402470098E23DaD0B7E86E14252F) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase AAPL](https://basescan.org/address/0x787f13dEa48Db0897CbCDD985de77809D837F988) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase AMD / USD](https://basescan.org/address/0xCF5fc199F6Fd382c06268Eb68205C134E533baF1) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase AMZN](https://basescan.org/address/0x06A8E4b3aBB3B7543d8396FB2B763d22820cB295) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase ANT / USD](https://basescan.org/address/0xeEDc7412E991a3F2BD693eb2aC7fB0F27d4660dA) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase COIN](https://basescan.org/address/0x408e44f504A7371a345F03a73dDC96A4b48e8aa7) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase CRCL](https://basescan.org/address/0x0231cF2635D1E17bB5c2462cc7504Ba1fBd61f33) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase GOOGL](https://basescan.org/address/0x5bF49E0ffA937CE2FfF033c739aD7C634c4D34F2) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase GOOGL (24/7)](https://basescan.org/address/0xdD9b9EC942477AA672a15adF91AC5089BD86cD85) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase INTC](https://basescan.org/address/0xAB657C39bac0D5886250D70849e2E3E008F2EECB) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase META](https://basescan.org/address/0x6526aE6797A76123638b863AeE4dD27Ba4E4b27D) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase MSFT](https://basescan.org/address/0xeB10A6c9aa7E537aEd766C08c35Dae35B321b18c) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase MSTR](https://basescan.org/address/0xB3cE282CD188b35DA0E38D8Bc7d58e33173D202a) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase NFLX / USD](https://basescan.org/address/0x47B87f45bD4b579c39384BfDEc9B22aF43946E23) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase NOW / USD](https://basescan.org/address/0x5DC18AD2c67B136f56B17352fFEC2B7685691269) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase NVDA](https://basescan.org/address/0x04689a41629776563E6822F76f2e57D148d28513) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase NVDA (24/7)](https://basescan.org/address/0x48D9731AF6cc55b879FE76a4Bd1A6c2C0bDaf944) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase ORCL / USD](https://basescan.org/address/0xA38eE6B67F266FdAcAcf7555226C792c75104687) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase PLTR / USD](https://basescan.org/address/0xe4A7ae370fbaed5B05F9bA1af56D2B5E10c8A0a5) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase SNDK](https://basescan.org/address/0x388b0dC46C0Fb05A74BeE0994fa5b02c6Fcca2eA) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase SPCX](https://basescan.org/address/0x6A634B235903C4ad6376892180d6fF8612e3Fa68) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase TSLA](https://basescan.org/address/0xFaf869185383a24F8cb00e27BdA6b63B9905DCb4) | ⚠️ error | — | 1d 0h | read failed |
| [Coinbase TSLA (24/7)](https://basescan.org/address/0xa5Ccd0315346b9A8A1D0AFEcD7Cc4e820e405e96) | ⚠️ error | — | 1d 0h | read failed |
| [Coinshift USPC Reserves](https://basescan.org/address/0xE1F1011D0043392174bF95F0725130E870AbACaa) | ⚠️ error | — | 1d 0h | read failed |
| [COMP / USD](https://basescan.org/address/0x9DDa783DE64A9d1A60c49ca761EbE528C35BA428) | ⚠️ error | — | 1d 0h | read failed |
| [CUSHY NAV](https://basescan.org/address/0x4f24d357baA4039d3e3392be1eA78B4B60284782) | ⚠️ error | — | 1d 0h | read failed |
| [DAI / USD](https://basescan.org/address/0x591e79239a7d679378eC8c847e5038150364C78F) | ⚠️ error | — | 1d 0h | read failed |
| [DEGEN / USD](https://basescan.org/address/0xE62BcE5D7CB9d16AB8b4D622538bc0A50A5799c2) | ⚠️ error | — | 1d 0h | read failed |
| [DOGE / USD](https://basescan.org/address/0x249d22434438889106DbB59a576a1787b115E52d) | ⚠️ error | — | 1d 0h | read failed |
| [DOGE / USD](https://basescan.org/address/0x304adeae3041d6D0745249FD4583e8C542De67d6) | ⚠️ error | — | 1d 0h | read failed |
| [ETH / USD](https://basescan.org/address/0x50015f8b17fb2C290Dde41fDc246ed0dcEE93a8b) | ⚠️ error | — | 20m | read failed |
| [ETH / USD](https://basescan.org/address/0x5731Ae06077c79A3B292498940211E0aE7130bd3) | ⚠️ error | — | 20m | read failed |
| [ETH / USD](https://basescan.org/address/0xa4250cE1aA15Ff4cb5E5a8655293b65694e436Ed) | ⚠️ error | — | 20m | read failed |
| [EUR / USD](https://basescan.org/address/0xc91D87E81faB8f93699ECf7Ee9B44D11e1D53F0F) | ⚠️ error | — | 1h 0m | read failed |
| [EURC / USD](https://basescan.org/address/0x9867186e52d2F1C2c565CDA6E747101Fa56501e0) | ⚠️ error | — | 1h 0m | read failed |
| [EURC / USD](https://basescan.org/address/0xDAe398520e2B67cd3f27aeF9Cf14D93D927f8250) | ⚠️ error | — | 1d 0h | read failed |
| [EURC / USD](https://basescan.org/address/0xa25cBF938Ace4b219a9d012971c7b4e898EF6c68) | ⚠️ error | — | 1d 0h | read failed |
| [ezETH / ETH Exchange Rate](https://basescan.org/address/0xC4300B7CF0646F0Fe4C5B2ACFCCC4dCA1346f5d8) | ⚠️ error | — | 1d 0h | read failed |
| [EZETH / ETH Exchange Rate](https://basescan.org/address/0x442f870a32Ea74C1A4630f7Dc357F8aBd552eF37) | ⚠️ error | — | 1d 0h | read failed |
| [FRNT Proof of Reserves](https://basescan.org/address/0xB93901c344325f89630C56458eD1dD27a76a2FCd) | ⚠️ error | — | 1d 0h | read failed |
| [GBP / USD](https://basescan.org/address/0xCceA6576904C118037695eB71195a5425E69Fa15) | ⚠️ error | — | 1d 0h | read failed |
| [GHO / USD](https://basescan.org/address/0x1B5FEF61Ff9B690364359b03cC07E060b12Bd3C1) | ⚠️ error | — | 1d 0h | read failed |
| [GHO / USD](https://basescan.org/address/0x42868EFcee13C0E71af89c04fF7d96f5bec479b0) | ⚠️ error | — | 1d 0h | read failed |
| [GLDY Reserves](https://basescan.org/address/0xf488FA1B4Ac8210bf0b2d212176ca28c48F86708) | ⚠️ error | — | 1d 0h | read failed |
| [HASTRAAUTO-WYLDS Exchange Rate](https://basescan.org/address/0x8171a7b9c323518eAEeE98C479C332D01adEe33d) | ⚠️ error | — | 1d 0h | read failed |
| [HASTRAPRIME / WYLDS Exchange Rate](https://basescan.org/address/0x6E6F7EA83Ff6DBF0e2b4527624f1D024d79E5e0d) | ⚠️ error | — | 1d 0h | read failed |
| [HASTRASMB-WYLDS Exchange Rate](https://basescan.org/address/0x59Cb875d5D5580f4F646701F014a020cd9b37EbC) | ⚠️ error | — | 1d 0h | read failed |
| [hBTC Reserves](https://basescan.org/address/0x7F137ff2C90880c5f23222eaa60A278B7D6a5308) | ⚠️ error | — | 1d 0h | read failed |
| [HOME / USD](https://basescan.org/address/0x121934C415937863d64ef93436169444633EE0d8) | ⚠️ error | — | 1d 0h | read failed |
| [HYPE / USD](https://basescan.org/address/0xEdB56c5DE751eD3182DDa337f7d9ab33cf091DcA) | ⚠️ error | — | 1d 0h | read failed |
| [IDR / USD](https://basescan.org/address/0x05A6cF213EcC5501A11a08EBefA4A8a60313ef97) | ⚠️ error | — | 1h 0m | read failed |
| [inETH / ETH Exchange Rate](https://basescan.org/address/0x83ac12dBb5Bd7Fa597ab2FFEc9F2F13DeDdFe163) | ⚠️ error | — | 1d 0h | read failed |
| [instETH / ETH Exchange Rate](https://basescan.org/address/0x9C6BF4884Ff0c7873652F7d5142FA3b9859a526D) | ⚠️ error | — | 1d 0h | read failed |
| [JITOSOL / USD](https://basescan.org/address/0x0ca181015d21A5ed19baFC17F2138883C2b16D54) | ⚠️ error | — | 1d 0h | read failed |
| [JITOSOL-SOL Calculated](https://basescan.org/address/0x4b28dFaF2aCaF982524a75409Ab59DFf85942Ad7) | ⚠️ error | — | 1d 0h | read failed |
| [LBTC / BTC](https://basescan.org/address/0x1E6c22AAA11F507af12034A5Dc4126A6A25DC8d2) | ⚠️ error | — | 1d 0h | read failed |
| [LBTC / BTC Exchange Rate](https://basescan.org/address/0xBf4892f41c753c5E1b03e8a7B425bd2679a6C224) | ⚠️ error | — | 1d 0h | read failed |
| [LBTC / USD](https://basescan.org/address/0x9e07546c9Fe8868855CD04B26051a26D1599E270) | ⚠️ error | — | 1d 0h | read failed |
| [LINK / ETH](https://basescan.org/address/0xc5E65227fe3385B88468F9A01600017cDC9F3A12) | ⚠️ error | — | 1d 0h | read failed |
| [LINK / USD](https://basescan.org/address/0x17CAb8FE31E32f08326e5E27412894e49B0f9D65) | ⚠️ error | — | 1d 0h | read failed |
| [LTC / USD](https://basescan.org/address/0xa03A14F790eb8F5Ff73227278a3bb6eDE57Dc8c9) | ⚠️ error | — | 1d 0h | read failed |
| [MAMO / USD](https://basescan.org/address/0xeF7541b388a77C1709a3d44BfBfC5c1ED3F0Ac94) | ⚠️ error | — | 1d 0h | read failed |
| [MEW / USD](https://basescan.org/address/0x9FB8b5A4b3FE655564f0c76616ae79DE90Cc7382) | ⚠️ error | — | 1d 0h | read failed |
| [MLN / USD](https://basescan.org/address/0x122b5334A8b55861dBc6729c294451471FbF318D) | ⚠️ error | — | 1d 0h | read failed |
| [MOG / USD](https://basescan.org/address/0x4aeb6D15769EaD32D0c5Be2940F40c7CFf53801d) | ⚠️ error | — | 1d 0h | read failed |
| [MORPHO / USD](https://basescan.org/address/0xe95e258bb6615d47515Fc849f8542dA651f12bF6) | ⚠️ error | — | 1d 0h | read failed |
| [MXN / USD](https://basescan.org/address/0xb87Eba1aF247453930B71B87e948049882B1A95e) | ⚠️ error | — | 1d 0h | read failed |
| [MXN / USD](https://basescan.org/address/0x9e8Ee77c76d4fa41306056D1C3196AF5da1600bd) | ⚠️ error | — | 1h 0m | read failed |
| [NGN / USD](https://basescan.org/address/0xdfbb5Cbc88E382de007bfe6CE99C388176ED80aD) | ⚠️ error | — | 1h 0m | read failed |
| [nvHOME NAV](https://basescan.org/address/0xfa2343eAbf72E25AA01d954C2234e063e1a349f7) | ⚠️ error | — | 1d 0h | read failed |
| [NZD / USD](https://basescan.org/address/0x06bdFe07E71C476157FC025d3cCD4BBe08e83EF9) | ⚠️ error | — | 1d 0h | read failed |
| [OP / USD](https://basescan.org/address/0x3E3A6bD129A63564FE7abde85FA67c3950569060) | ⚠️ error | — | 1d 0h | read failed |
| [OUSD / USD](https://basescan.org/address/0xa718561C4592217b9fa301ADdD183FE4F347E096) | ⚠️ error | — | 1d 0h | read failed |
| [PAXG / USD](https://basescan.org/address/0xd49c546D32D5472a7F7704EC183128512a1B2fcb) | ⚠️ error | — | 1d 0h | read failed |
| [PCE Price Index — Level](https://basescan.org/address/0x18A3fcA54FaC5B05837205bA4b823fc56191F793) | ⚠️ error | — | 35d 0h | read failed |
| [PCE Price Index — Percent Change (Annual Rate)](https://basescan.org/address/0x2a18E2d46Cb067b69e0759dB39b16597fC42D962) | ⚠️ error | — | 35d 0h | read failed |
| [PEPE / USD](https://basescan.org/address/0xB48ac6409C0c3718b956089b0fFE295A10ACDdad) | ⚠️ error | — | 1d 0h | read failed |
| [PHP / USD](https://basescan.org/address/0x0396000dc82bfAEe746A9Ac6dC69dAd3223Ca9c6) | ⚠️ error | — | 1d 0h | read failed |
| [POL / USD](https://basescan.org/address/0x5E988c11a4f92155C30D9fb69Ed75597f712B113) | ⚠️ error | — | 1d 0h | read failed |
| [pufETH / ETH Exchange Rate](https://basescan.org/address/0x69a1d14a4e58e97EDE8337DE61eEB2e4a55886E0) | ⚠️ error | — | 1d 0h | read failed |
| [RDNT / USD](https://basescan.org/address/0xEf2E24ba6def99B5e0b71F6CDeaF294b02163094) | ⚠️ error | — | 1d 0h | read failed |
| [Real Final Sales to Private Domestic Purchasers — Level](https://basescan.org/address/0x65623109aA4561AD3cfF503542083548CeD7e085) | ⚠️ error | — | 35d 0h | read failed |
| [Real Final Sales to Private Domestic Purchasers — Percent Change (Annual Rate)](https://basescan.org/address/0xe2b3688371130f333443428Cf03f27Ce0378F9dC) | ⚠️ error | — | 35d 0h | read failed |
| [Real GDP — Level](https://basescan.org/address/0x0df397aFE00085C138a99eFB39C498e08eB95aD1) | ⚠️ error | — | 35d 0h | read failed |
| [Real GDP — Percent Change (Annual Rate)](https://basescan.org/address/0xe0eda54fC1362C0d7d0ff855E4fCEA79916Fe094) | ⚠️ error | — | 35d 0h | read failed |
| [RETH / ETH](https://basescan.org/address/0xf397bF97280B488cA19ee3093E81C0a77F02e9a5) | ⚠️ error | — | 1d 0h | read failed |
| [rETH / ETH Exchange Rate](https://basescan.org/address/0x1E6A29666288a310326B37d823Fe4Ea3937424D2) | ⚠️ error | — | 1d 0h | read failed |
| [RLUSD / USD](https://basescan.org/address/0x900E653c6b25eCf1eF43525fcCC5263E654085cc) | ⚠️ error | — | 1d 0h | read failed |
| [RSETH / ETH](https://basescan.org/address/0xd7221b10FBBC1e1ba95Fd0B4D031C15f7F365296) | ⚠️ error | — | 1d 0h | read failed |
| [rsETH / ETH Exchange Rate](https://basescan.org/address/0x99DAf760d2CFB770cc17e883dF45454FE421616b) | ⚠️ error | — | 1d 0h | read failed |
| [rsETH / ETH Exchange Rate](https://basescan.org/address/0xAc0a5bB171350536207245afB0EB269b8195501B) | ⚠️ error | — | 1d 0h | read failed |
| [RSR / USD](https://basescan.org/address/0xAa98aE504658766Dfe11F31c5D95a0bdcABDe0b1) | ⚠️ error | — | 1d 0h | read failed |
| [rswETH / ETH Exchange Rate](https://basescan.org/address/0x97b770B0200CCe161907a9cbe0C6B177679f8F7C) | ⚠️ error | — | 1d 0h | read failed |
| [rwaUSD NAV](https://basescan.org/address/0xD8B5397eDE8B83553BdFCCAA496dd771c5336D37) | ⚠️ error | — | 1d 0h | read failed |
| [SAVUSD / AVUSD Exchange Rate](https://basescan.org/address/0xAc5287ad4B1629a88964085FDD1F7d45f8032D33) | ⚠️ error | — | 1d 0h | read failed |
| [sfrxETH-frxETH Exchange Rate](https://basescan.org/address/0x1Eba1d6941088c8FCE2CbcaC80754C77871aD093) | ⚠️ error | — | 1d 0h | read failed |
| [SGD / USD](https://basescan.org/address/0x81575495532fB311Efc5C993B612564274F0949b) | ⚠️ error | — | 1d 0h | read failed |
| [SHIB / USD](https://basescan.org/address/0xC8D5D660bb585b68fa0263EeD7B4224a5FC99669) | ⚠️ error | — | 1d 0h | read failed |
| [SNX / USD](https://basescan.org/address/0xe3971Ed6F1A5903321479Ef3148B5950c0612075) | ⚠️ error | — | 1d 0h | read failed |
| [SOL / USD](https://basescan.org/address/0xDa5Fd22F9382e57534fEdA4fF544878aa1cf401f) | ⚠️ error | — | 1d 0h | read failed |
| [SOL / USD](https://basescan.org/address/0x5D424D5a664a9f3c820F422297077d49877F9C93) | ⚠️ error | — | 1d 0h | read failed |
| [SolvBTC.BBN / SolvBTC Exchange Rate](https://basescan.org/address/0x67283A47E470afbCcc4aC74ccC32401a81027691) | ⚠️ error | — | 1d 0h | read failed |
| [STETH / ETH](https://basescan.org/address/0xf586d0728a47229e747d824a939000Cf21dEF5A0) | ⚠️ error | — | 1d 0h | read failed |
| [SUI / USD](https://basescan.org/address/0x491a921c41d6a97C57426E0c0108a231cd6E5f60) | ⚠️ error | — | 1d 0h | read failed |
| [SUPEROETHB / ETH](https://basescan.org/address/0x39C6E14CdE46D4FFD9F04Ff159e7ce8eC20E10B4) | ⚠️ error | — | 1d 0h | read failed |
| [SUSD.INFRA / USD.INFRA Exchange Rate](https://basescan.org/address/0x305E34a9B9D544d822E5BEF37A1d3427cB80cb35) | ⚠️ error | — | 1d 0h | read failed |
| [SUSDAI / USDAI Exchange Rate](https://basescan.org/address/0x1a42ec779Ed3e5249d9b83Ad6B51492953080Ad9) | ⚠️ error | — | 1d 0h | read failed |
| [sUSDe / USD](https://basescan.org/address/0x79cf4a31B29D69191f0b6E97916eB93FEB81E533) | ⚠️ error | — | 1d 0h | read failed |
| [sUSDe / USDe Exchange Rate](https://basescan.org/address/0xdEd37FC1400B8022968441356f771639ad1B23aA) | ⚠️ error | — | 1d 0h | read failed |
| [sUSDS / USDS Exchange Rate](https://basescan.org/address/0x906B24a339b848369B24Dc9Ed368b947fB9693bf) | ⚠️ error | — | 1d 0h | read failed |
| [sUSDz / USDz Exchange Rate](https://basescan.org/address/0xD89c7fFB39C44b17EAecd8717a75A36c19C07582) | ⚠️ error | — | 1d 0h | read failed |
| [swBTC / WBTC Exchange Rate](https://basescan.org/address/0xBD867487712ADeC5A59b9Ae475Ee942f652B4C91) | ⚠️ error | — | 1d 0h | read failed |
| [syrupUSDC-USDC Exchange Rate](https://basescan.org/address/0x311D3A3faA1d5939c681E33C2CDAc041FF388EB2) | ⚠️ error | — | 1d 0h | read failed |
| [SYZUSD / YZUSD Exchange Rate](https://basescan.org/address/0x3F9CEfb94A6443Eb5CdbF94927da8192a8793617) | ⚠️ error | — | 1d 0h | read failed |
| [TBTC / USD](https://basescan.org/address/0x6D75BFB5A5885f841b132198C9f0bE8c872057BF) | ⚠️ error | — | 1d 0h | read failed |
| [Tenbin Aggregated Off-Chain Reserves](https://basescan.org/address/0x7b1C8C60c05913aF3Aa21BaE3B32A02Ab4f39Bd3) | ⚠️ error | — | 1d 0h | read failed |
| [tETH / wstETH Exchange Rate](https://basescan.org/address/0x8004571d9f54dE016fc3D448e7AEe2d70947727A) | ⚠️ error | — | 1d 0h | read failed |
| [TETH Reserves](https://basescan.org/address/0x0b68ac37a1668DAaab1882543368E076C38C40e9) | ⚠️ error | — | 1d 0h | read failed |
| [TRUMP / USD](https://basescan.org/address/0x7bAfa1Af54f17cC0775a1Cf813B9fF5dED2C51E5) | ⚠️ error | — | 1d 0h | read failed |
| [TRY / USD](https://basescan.org/address/0x29413773e7CD4Dfd6Ad89a50887877b88a6C592C) | ⚠️ error | — | 1h 0m | read failed |
| [ultraETHs / ETH Exchange Rate](https://basescan.org/address/0xbb9786e37D54251477EbC1325b04ACdCA18C2254) | ⚠️ error | — | 1d 0h | read failed |
| [uniBTC / BTC Exchange Rate](https://basescan.org/address/0xbC7c5023eE571e4D9C4890C90a16be05c1EEf410) | ⚠️ error | — | 1d 0h | read failed |
| [USD / ARS](https://basescan.org/address/0x9eb8a54d0590798880C665C7A6d51B95f4078Ad7) | ⚠️ error | — | 1d 0h | read failed |
| [USD3 / USDC Exchange Rate](https://basescan.org/address/0xd5Fd5d3D0eF013c5E855b19a229436029500aBB9) | ⚠️ error | — | 1d 0h | read failed |
| [USDAI / USD](https://basescan.org/address/0xFCb2C36ac8A91cE9D3c94590ED239E1f683467fe) | ⚠️ error | — | 1d 0h | read failed |
| [USDC / USD](https://basescan.org/address/0x458138Fc0D67027E9A6778ef40a6ffC318c69061) | ⚠️ error | — | 1d 0h | read failed |
| [USDC / USD](https://basescan.org/address/0x7e860098F58bBFC8648a4311b374B1D669a2bc6B) | ⚠️ error | — | 1d 0h | read failed |
| [USDC / USD](https://basescan.org/address/0xd0Dc8c910565D94D408729D16bE5467B5d7633Ad) | ⚠️ error | — | 1d 0h | read failed |
| [USDe / USD](https://basescan.org/address/0x790181e93e9F4Eedb5b864860C12e4d2CffFe73B) | ⚠️ error | — | 1h 0m | read failed |
| [USDO Reserves](https://basescan.org/address/0x5218Ebeb96bD2bAFe21F9b143f5672552629ba79) | ⚠️ error | — | 1d 0h | read failed |
| [USDS / USD](https://basescan.org/address/0x2330aaE3bca5F05169d5f4597964D44522F62930) | ⚠️ error | — | 1d 0h | read failed |
| [USDT / USD](https://basescan.org/address/0xf19d560eB8d2ADf07BD6D13ed03e1D11215721F9) | ⚠️ error | — | 1d 0h | read failed |
| [USDT / USD](https://basescan.org/address/0xE6c6bf78308C46bad5Cae5D0ed44b36370b4B00d) | ⚠️ error | — | 1d 0h | read failed |
| [USDT / USD](https://basescan.org/address/0xE5fa3A4e4208858ADdf2CDb4e12651E89f1f1A70) | ⚠️ error | — | 1d 0h | read failed |
| [VIRTUAL / USD](https://basescan.org/address/0xEaf310161c9eF7c813A14f8FEF6Fb271434019F7) | ⚠️ error | — | 1d 0h | read failed |
| [VVV / USD](https://basescan.org/address/0xaABc55Ca55D70B034e4daA2551A224239890282F) | ⚠️ error | — | 1d 0h | read failed |
| [vyUSD-USD Exchange Rate](https://basescan.org/address/0x99C098FA069B120dd81E56c0f2178093cc7a851f) | ⚠️ error | — | 1h 0m | read failed |
| [WBTC / USD](https://basescan.org/address/0xCCADC697c55bbB68dc5bCdf8d3CBe83CdD4E071E) | ⚠️ error | — | 20m | read failed |
| [weETH / eETH Exchange Rate](https://basescan.org/address/0x35e9D7001819Ea3B39Da906aE6b06A62cfe2c181) | ⚠️ error | — | 1d 0h | read failed |
| [WEETH / EETH Exchange Rate](https://basescan.org/address/0xd71cdcAaea1Ce61146CD7257BE65412007a62819) | ⚠️ error | — | 1d 0h | read failed |
| [weETH / ETH](https://basescan.org/address/0xFC1415403EbB0c693f9a7844b92aD2Ff24775C65) | ⚠️ error | — | 1d 0h | read failed |
| [WELL / USD](https://basescan.org/address/0xc15d9944dAefE2dB03e53bef8DDA25a56832C5fe) | ⚠️ error | — | 1d 0h | read failed |
| [wOETH / OETH Exchange Rate](https://basescan.org/address/0xe96EB1EDa83d18cbac224233319FA5071464e1b9) | ⚠️ error | — | 1d 0h | read failed |
| [wrsETH-ETH Exchange Rate](https://basescan.org/address/0xe8dD07CCf5BC4922424140E44Eb970F5950725ef) | ⚠️ error | — | 1d 0h | read failed |
| [WSTETH / ETH](https://basescan.org/address/0x43a5C292A453A3bF3606fa856197f09D7B74251a) | ⚠️ error | — | 1d 0h | read failed |
| [WSTETH / STETH Exchange Rate](https://basescan.org/address/0xfd14a390149e23F972AbC9B7E31d3B1fdf508B38) | ⚠️ error | — | 1d 0h | read failed |
| [wstETH-stETH Exchange Rate](https://basescan.org/address/0xB88BAc61a4Ca37C43a3725912B1f472c9A5bc061) | ⚠️ error | — | 1d 0h | read failed |
| [wstUSR / stUSR Exchange Rate](https://basescan.org/address/0x0594c1a01375c1151c2ca78BE4870836EbFA9846) | ⚠️ error | — | 1d 0h | read failed |
| [XAG / USD](https://basescan.org/address/0x7dBC779B2A6F9B9AaB83a2dED78A2F7E9e203f0c) | ⚠️ error | — | 1d 0h | read failed |
| [XAU / USD](https://basescan.org/address/0x5213eBB69743b85644dbB6E25cdF994aFBb8cF31) | ⚠️ error | — | 1d 0h | read failed |
| [XDC / USD](https://basescan.org/address/0x237A94A589DD38DF7e50CeFDa0b8916a54d01ecC) | ⚠️ error | — | 4h 0m | read failed |
| [XGLD / XAUT Exchange Rate](https://basescan.org/address/0xDbc71D0ca5F37dB7A9a45E5c0C46FfFe5E7C24B5) | ⚠️ error | — | 1d 0h | read failed |
| [XRP / USD](https://basescan.org/address/0xF35059FB4471333F81E4F39fA40260FF53Dc340b) | ⚠️ error | — | 1d 0h | read failed |
| [XRP / USD](https://basescan.org/address/0x281F1D237Fa1382d96f7A4fd190500D182042e3b) | ⚠️ error | — | 1d 0h | read failed |
| [xSolvBTC NAV](https://basescan.org/address/0x17738F7dacFc1De7d06f22cC52211EBf68744dBA) | ⚠️ error | — | 1d 0h | read failed |
| [YBTC-BTC Exchange Rate](https://basescan.org/address/0x95Eba7bE2f755a298984bd714822994f1d4B6313) | ⚠️ error | — | 1d 0h | read failed |
| [YETH-ETH Exchange Rate](https://basescan.org/address/0xaE95742Cf839529798Bcd1610c6E0AFEBA0cBC03) | ⚠️ error | — | 1d 0h | read failed |
| [YFI / USD](https://basescan.org/address/0xD40e758b5eC80820B68DFC302fc5Ce1239083548) | ⚠️ error | — | 1d 0h | read failed |
| [ynETH / ETH Exchange Rate](https://basescan.org/address/0xb4482096e3cdE116C15fC0D700a73a58FEdeB8c0) | ⚠️ error | — | 1d 0h | read failed |
| [ynETHx / ETH Exchange Rate](https://basescan.org/address/0x4e7dB2f9a28348AB48a968dd4217D565D1F15Ba4) | ⚠️ error | — | 1d 0h | read failed |
| [yUSD / USD Exchange Rate](https://basescan.org/address/0xc1a849217F3BaB97F1a46b990e369D6705B4be96) | ⚠️ error | — | 1h 0m | read failed |
| [YZUSD / USD Exchange Rate](https://basescan.org/address/0x8fE0F94529Ed72b171ca29ca317abb80DB7D3f8c) | ⚠️ error | — | 1d 0h | read failed |
| [ZAR / USD](https://basescan.org/address/0x2ecc8A8B370fC6a217166b2782a35339bEBEe98B) | ⚠️ error | — | 1h 0m | read failed |
| [ZEC / USD](https://basescan.org/address/0x69e5BC4988a9AF30Ec827C5609c0D41028446ec0) | ⚠️ error | — | 1d 0h | read failed |
| [ZRO / USD](https://basescan.org/address/0xdc31a4CCfCA039BeC6222e20BE7770E12581bfEB) | ⚠️ error | — | 1d 0h | read failed |

<details><summary><b>All 196 feeds</b></summary>

| Feed | Value | Age | Heartbeat | Status |
| --- | ---: | ---: | ---: | --- |
| [AAVE / USD](https://basescan.org/address/0x65B5d02E1Fff839b8B67Fa26F8540e5f11454316) | — | — | 1d 0h | ⚠️ error |
| [AAVE / USD](https://basescan.org/address/0x3d6774EF702A10b20FCa8Ed40FC022f7E4938e07) | — | — | 1d 0h | ⚠️ error |
| [AAVE Network Emergency Count (Base)](https://basescan.org/address/0xd9c5B59A913d75AC44EB51b7E0F3f5B58816ECAc) | — | — | 1d 0h | ⚠️ error |
| [ADA / USD](https://basescan.org/address/0x5299a0e1e79BaebA0EAB96C10727DF35489aAA38) | — | — | 1d 0h | ⚠️ error |
| [ADA / USD](https://basescan.org/address/0xf4DF589BeAbE63fEF977c73b9150BD2bdA1e346C) | — | — | 1d 0h | ⚠️ error |
| [AERO / USD](https://basescan.org/address/0x4EC5970fC728C5f65ba413992CD5fF6FD70fcfF0) | — | — | 1d 0h | ⚠️ error |
| [AMP / USD](https://basescan.org/address/0x1688e4B274a4CC9fD398EbA6Ae4dfb6528A9D2bc) | — | — | 1d 0h | ⚠️ error |
| [APT / USD](https://basescan.org/address/0x88a98431C25329AA422B21D147c1518b34dD36F4) | — | — | 1d 0h | ⚠️ error |
| [APXUSD / USD Exchange Rate](https://basescan.org/address/0x2B5f2D558BEb94d2FE5D97f53b564B5e17715c39) | — | — | 1d 0h | ⚠️ error |
| [ARKB Reserves](https://basescan.org/address/0xB366E8Efb9661323ff477CedF70f55F897D6cFeA) | — | — | 1d 0h | ⚠️ error |
| [ARS / USD](https://basescan.org/address/0xaf992a6ad37b4878cF9c31f082B178860e268cE3) | — | — | 1d 0h | ⚠️ error |
| [ARSx Proof of Reserves](https://basescan.org/address/0x4F2fe331C8EB0fb8A84A4d893C87Cf28A36Ab093) | — | — | 1d 0h | ⚠️ error |
| [AUD / USD](https://basescan.org/address/0x46e51B8cA41d709928EdA9Ae43e42193E6CDf229) | — | — | 1d 0h | ⚠️ error |
| [AVAX / USD](https://basescan.org/address/0xE70f2D34Fd04046aaEC26a198A35dD8F2dF5cd92) | — | — | 1d 0h | ⚠️ error |
| [AVNT / USD](https://basescan.org/address/0x50997b806B574501cC34a2a6d845e4dc1Bd9Aa8c) | — | — | 1d 0h | ⚠️ error |
| [AXL / USD](https://basescan.org/address/0x676C4C6C31D97A5581D3204C04A8125B350E2F9D) | — | — | 1d 0h | ⚠️ error |
| [BNB / USD](https://basescan.org/address/0x4b7836916781CAAfbb7Bd1E5FDd20ED544B453b1) | — | — | 1d 0h | ⚠️ error |
| [BRL / USD](https://basescan.org/address/0x0b0E64c05083FdF9ED7C5D3d8262c4216eFc9394) | — | — | 1h 0m | ⚠️ error |
| [BTC / USD](https://basescan.org/address/0x32F587986D3fb47601157c19615d568BeD0BCabc) | — | — | 20m | ⚠️ error |
| [BTC / USD](https://basescan.org/address/0xC01502b887D09B0f329981764268fC32a94cB453) | — | — | 20m | ⚠️ error |
| [BTC / USD](https://basescan.org/address/0x8D9e0911A532e2a3C005667B475E6F9742355f2b) | — | — | 20m | ⚠️ error |
| [CAD / USD](https://basescan.org/address/0xA840145F87572E82519d578b1F36340368a25D5d) | — | — | 1h 0m | ⚠️ error |
| [cbBTC / USD](https://basescan.org/address/0x07DA0E54543a844a80ABE69c8A12F22B3aA59f9D) | — | — | 20m | ⚠️ error |
| [CBBTC / USD](https://basescan.org/address/0x10509b4053385b49145Fab2D6B1c58e96Eac5b79) | — | — | 1d 0h | ⚠️ error |
| [cbBTC Reserves](https://basescan.org/address/0x0F8E057D1D7b282EF968D26E9cB432617dF52519) | — | — | 1d 0h | ⚠️ error |
| [CBDOGE / USD](https://basescan.org/address/0x95051De9Db5Cac61682f64505006f2991dEaB3c2) | — | — | 1d 0h | ⚠️ error |
| [CBETH / ETH](https://basescan.org/address/0x806b4Ac04501c29769051e42783cF04dCE41440b) | — | — | 1d 0h | ⚠️ error |
| [CBETH / USD](https://basescan.org/address/0xd7818272B9e248357d13057AAb0B417aF31E817d) | — | — | 20m | ⚠️ error |
| [cbETH-ETH Exchange Rate](https://basescan.org/address/0x868a501e68F3D1E89CfC0D22F6b22E8dabce5F04) | — | — | 1d 0h | ⚠️ error |
| [CBXRP / USD](https://basescan.org/address/0xEEe1a9D5A0C36d99972C057Cb959267e88Ab9160) | — | — | 1d 0h | ⚠️ error |
| [ccUSDC / USDC Exchange Rate](https://basescan.org/address/0x1Bb54D3d4edBB52B83BC89Da5B176Facc90D46bc) | — | — | 1d 0h | ⚠️ error |
| [CHF / USD](https://basescan.org/address/0x3A1d6444fb6a402470098E23DaD0B7E86E14252F) | — | — | 1d 0h | ⚠️ error |
| [Coinbase AAPL](https://basescan.org/address/0x787f13dEa48Db0897CbCDD985de77809D837F988) | — | — | 1d 0h | ⚠️ error |
| [Coinbase AMD / USD](https://basescan.org/address/0xCF5fc199F6Fd382c06268Eb68205C134E533baF1) | — | — | 1d 0h | ⚠️ error |
| [Coinbase AMZN](https://basescan.org/address/0x06A8E4b3aBB3B7543d8396FB2B763d22820cB295) | — | — | 1d 0h | ⚠️ error |
| [Coinbase ANT / USD](https://basescan.org/address/0xeEDc7412E991a3F2BD693eb2aC7fB0F27d4660dA) | — | — | 1d 0h | ⚠️ error |
| [Coinbase COIN](https://basescan.org/address/0x408e44f504A7371a345F03a73dDC96A4b48e8aa7) | — | — | 1d 0h | ⚠️ error |
| [Coinbase CRCL](https://basescan.org/address/0x0231cF2635D1E17bB5c2462cc7504Ba1fBd61f33) | — | — | 1d 0h | ⚠️ error |
| [Coinbase GOOGL](https://basescan.org/address/0x5bF49E0ffA937CE2FfF033c739aD7C634c4D34F2) | — | — | 1d 0h | ⚠️ error |
| [Coinbase GOOGL (24/7)](https://basescan.org/address/0xdD9b9EC942477AA672a15adF91AC5089BD86cD85) | — | — | 1d 0h | ⚠️ error |
| [Coinbase INTC](https://basescan.org/address/0xAB657C39bac0D5886250D70849e2E3E008F2EECB) | — | — | 1d 0h | ⚠️ error |
| [Coinbase META](https://basescan.org/address/0x6526aE6797A76123638b863AeE4dD27Ba4E4b27D) | — | — | 1d 0h | ⚠️ error |
| [Coinbase MSFT](https://basescan.org/address/0xeB10A6c9aa7E537aEd766C08c35Dae35B321b18c) | — | — | 1d 0h | ⚠️ error |
| [Coinbase MSTR](https://basescan.org/address/0xB3cE282CD188b35DA0E38D8Bc7d58e33173D202a) | — | — | 1d 0h | ⚠️ error |
| [Coinbase NFLX / USD](https://basescan.org/address/0x47B87f45bD4b579c39384BfDEc9B22aF43946E23) | — | — | 1d 0h | ⚠️ error |
| [Coinbase NOW / USD](https://basescan.org/address/0x5DC18AD2c67B136f56B17352fFEC2B7685691269) | — | — | 1d 0h | ⚠️ error |
| [Coinbase NVDA](https://basescan.org/address/0x04689a41629776563E6822F76f2e57D148d28513) | — | — | 1d 0h | ⚠️ error |
| [Coinbase NVDA (24/7)](https://basescan.org/address/0x48D9731AF6cc55b879FE76a4Bd1A6c2C0bDaf944) | — | — | 1d 0h | ⚠️ error |
| [Coinbase ORCL / USD](https://basescan.org/address/0xA38eE6B67F266FdAcAcf7555226C792c75104687) | — | — | 1d 0h | ⚠️ error |
| [Coinbase PLTR / USD](https://basescan.org/address/0xe4A7ae370fbaed5B05F9bA1af56D2B5E10c8A0a5) | — | — | 1d 0h | ⚠️ error |
| [Coinbase SNDK](https://basescan.org/address/0x388b0dC46C0Fb05A74BeE0994fa5b02c6Fcca2eA) | — | — | 1d 0h | ⚠️ error |
| [Coinbase SPCX](https://basescan.org/address/0x6A634B235903C4ad6376892180d6fF8612e3Fa68) | — | — | 1d 0h | ⚠️ error |
| [Coinbase TSLA](https://basescan.org/address/0xFaf869185383a24F8cb00e27BdA6b63B9905DCb4) | — | — | 1d 0h | ⚠️ error |
| [Coinbase TSLA (24/7)](https://basescan.org/address/0xa5Ccd0315346b9A8A1D0AFEcD7Cc4e820e405e96) | — | — | 1d 0h | ⚠️ error |
| [Coinshift USPC Reserves](https://basescan.org/address/0xE1F1011D0043392174bF95F0725130E870AbACaa) | — | — | 1d 0h | ⚠️ error |
| [COMP / USD](https://basescan.org/address/0x9DDa783DE64A9d1A60c49ca761EbE528C35BA428) | — | — | 1d 0h | ⚠️ error |
| [CUSHY NAV](https://basescan.org/address/0x4f24d357baA4039d3e3392be1eA78B4B60284782) | — | — | 1d 0h | ⚠️ error |
| [DAI / USD](https://basescan.org/address/0x591e79239a7d679378eC8c847e5038150364C78F) | — | — | 1d 0h | ⚠️ error |
| [DEGEN / USD](https://basescan.org/address/0xE62BcE5D7CB9d16AB8b4D622538bc0A50A5799c2) | — | — | 1d 0h | ⚠️ error |
| [DOGE / USD](https://basescan.org/address/0x249d22434438889106DbB59a576a1787b115E52d) | — | — | 1d 0h | ⚠️ error |
| [DOGE / USD](https://basescan.org/address/0x304adeae3041d6D0745249FD4583e8C542De67d6) | — | — | 1d 0h | ⚠️ error |
| [ETH / USD](https://basescan.org/address/0x50015f8b17fb2C290Dde41fDc246ed0dcEE93a8b) | — | — | 20m | ⚠️ error |
| [ETH / USD](https://basescan.org/address/0x5731Ae06077c79A3B292498940211E0aE7130bd3) | — | — | 20m | ⚠️ error |
| [ETH / USD](https://basescan.org/address/0xa4250cE1aA15Ff4cb5E5a8655293b65694e436Ed) | — | — | 20m | ⚠️ error |
| [EUR / USD](https://basescan.org/address/0xc91D87E81faB8f93699ECf7Ee9B44D11e1D53F0F) | — | — | 1h 0m | ⚠️ error |
| [EURC / USD](https://basescan.org/address/0x9867186e52d2F1C2c565CDA6E747101Fa56501e0) | — | — | 1h 0m | ⚠️ error |
| [EURC / USD](https://basescan.org/address/0xDAe398520e2B67cd3f27aeF9Cf14D93D927f8250) | — | — | 1d 0h | ⚠️ error |
| [EURC / USD](https://basescan.org/address/0xa25cBF938Ace4b219a9d012971c7b4e898EF6c68) | — | — | 1d 0h | ⚠️ error |
| [ezETH / ETH Exchange Rate](https://basescan.org/address/0xC4300B7CF0646F0Fe4C5B2ACFCCC4dCA1346f5d8) | — | — | 1d 0h | ⚠️ error |
| [EZETH / ETH Exchange Rate](https://basescan.org/address/0x442f870a32Ea74C1A4630f7Dc357F8aBd552eF37) | — | — | 1d 0h | ⚠️ error |
| [FRNT Proof of Reserves](https://basescan.org/address/0xB93901c344325f89630C56458eD1dD27a76a2FCd) | — | — | 1d 0h | ⚠️ error |
| [GBP / USD](https://basescan.org/address/0xCceA6576904C118037695eB71195a5425E69Fa15) | — | — | 1d 0h | ⚠️ error |
| [GHO / USD](https://basescan.org/address/0x1B5FEF61Ff9B690364359b03cC07E060b12Bd3C1) | — | — | 1d 0h | ⚠️ error |
| [GHO / USD](https://basescan.org/address/0x42868EFcee13C0E71af89c04fF7d96f5bec479b0) | — | — | 1d 0h | ⚠️ error |
| [GLDY Reserves](https://basescan.org/address/0xf488FA1B4Ac8210bf0b2d212176ca28c48F86708) | — | — | 1d 0h | ⚠️ error |
| [HASTRAAUTO-WYLDS Exchange Rate](https://basescan.org/address/0x8171a7b9c323518eAEeE98C479C332D01adEe33d) | — | — | 1d 0h | ⚠️ error |
| [HASTRAPRIME / WYLDS Exchange Rate](https://basescan.org/address/0x6E6F7EA83Ff6DBF0e2b4527624f1D024d79E5e0d) | — | — | 1d 0h | ⚠️ error |
| [HASTRASMB-WYLDS Exchange Rate](https://basescan.org/address/0x59Cb875d5D5580f4F646701F014a020cd9b37EbC) | — | — | 1d 0h | ⚠️ error |
| [hBTC Reserves](https://basescan.org/address/0x7F137ff2C90880c5f23222eaa60A278B7D6a5308) | — | — | 1d 0h | ⚠️ error |
| [HOME / USD](https://basescan.org/address/0x121934C415937863d64ef93436169444633EE0d8) | — | — | 1d 0h | ⚠️ error |
| [HYPE / USD](https://basescan.org/address/0xEdB56c5DE751eD3182DDa337f7d9ab33cf091DcA) | — | — | 1d 0h | ⚠️ error |
| [IDR / USD](https://basescan.org/address/0x05A6cF213EcC5501A11a08EBefA4A8a60313ef97) | — | — | 1h 0m | ⚠️ error |
| [inETH / ETH Exchange Rate](https://basescan.org/address/0x83ac12dBb5Bd7Fa597ab2FFEc9F2F13DeDdFe163) | — | — | 1d 0h | ⚠️ error |
| [instETH / ETH Exchange Rate](https://basescan.org/address/0x9C6BF4884Ff0c7873652F7d5142FA3b9859a526D) | — | — | 1d 0h | ⚠️ error |
| [JITOSOL / USD](https://basescan.org/address/0x0ca181015d21A5ed19baFC17F2138883C2b16D54) | — | — | 1d 0h | ⚠️ error |
| [JITOSOL-SOL Calculated](https://basescan.org/address/0x4b28dFaF2aCaF982524a75409Ab59DFf85942Ad7) | — | — | 1d 0h | ⚠️ error |
| [LBTC / BTC](https://basescan.org/address/0x1E6c22AAA11F507af12034A5Dc4126A6A25DC8d2) | — | — | 1d 0h | ⚠️ error |
| [LBTC / BTC Exchange Rate](https://basescan.org/address/0xBf4892f41c753c5E1b03e8a7B425bd2679a6C224) | — | — | 1d 0h | ⚠️ error |
| [LBTC / USD](https://basescan.org/address/0x9e07546c9Fe8868855CD04B26051a26D1599E270) | — | — | 1d 0h | ⚠️ error |
| [LINK / ETH](https://basescan.org/address/0xc5E65227fe3385B88468F9A01600017cDC9F3A12) | — | — | 1d 0h | ⚠️ error |
| [LINK / USD](https://basescan.org/address/0x17CAb8FE31E32f08326e5E27412894e49B0f9D65) | — | — | 1d 0h | ⚠️ error |
| [LTC / USD](https://basescan.org/address/0xa03A14F790eb8F5Ff73227278a3bb6eDE57Dc8c9) | — | — | 1d 0h | ⚠️ error |
| [MAMO / USD](https://basescan.org/address/0xeF7541b388a77C1709a3d44BfBfC5c1ED3F0Ac94) | — | — | 1d 0h | ⚠️ error |
| [MEW / USD](https://basescan.org/address/0x9FB8b5A4b3FE655564f0c76616ae79DE90Cc7382) | — | — | 1d 0h | ⚠️ error |
| [MLN / USD](https://basescan.org/address/0x122b5334A8b55861dBc6729c294451471FbF318D) | — | — | 1d 0h | ⚠️ error |
| [MOG / USD](https://basescan.org/address/0x4aeb6D15769EaD32D0c5Be2940F40c7CFf53801d) | — | — | 1d 0h | ⚠️ error |
| [MORPHO / USD](https://basescan.org/address/0xe95e258bb6615d47515Fc849f8542dA651f12bF6) | — | — | 1d 0h | ⚠️ error |
| [MXN / USD](https://basescan.org/address/0xb87Eba1aF247453930B71B87e948049882B1A95e) | — | — | 1d 0h | ⚠️ error |
| [MXN / USD](https://basescan.org/address/0x9e8Ee77c76d4fa41306056D1C3196AF5da1600bd) | — | — | 1h 0m | ⚠️ error |
| [NGN / USD](https://basescan.org/address/0xdfbb5Cbc88E382de007bfe6CE99C388176ED80aD) | — | — | 1h 0m | ⚠️ error |
| [nvHOME NAV](https://basescan.org/address/0xfa2343eAbf72E25AA01d954C2234e063e1a349f7) | — | — | 1d 0h | ⚠️ error |
| [NZD / USD](https://basescan.org/address/0x06bdFe07E71C476157FC025d3cCD4BBe08e83EF9) | — | — | 1d 0h | ⚠️ error |
| [OP / USD](https://basescan.org/address/0x3E3A6bD129A63564FE7abde85FA67c3950569060) | — | — | 1d 0h | ⚠️ error |
| [OUSD / USD](https://basescan.org/address/0xa718561C4592217b9fa301ADdD183FE4F347E096) | — | — | 1d 0h | ⚠️ error |
| [PAXG / USD](https://basescan.org/address/0xd49c546D32D5472a7F7704EC183128512a1B2fcb) | — | — | 1d 0h | ⚠️ error |
| [PCE Price Index — Level](https://basescan.org/address/0x18A3fcA54FaC5B05837205bA4b823fc56191F793) | — | — | 35d 0h | ⚠️ error |
| [PCE Price Index — Percent Change (Annual Rate)](https://basescan.org/address/0x2a18E2d46Cb067b69e0759dB39b16597fC42D962) | — | — | 35d 0h | ⚠️ error |
| [PEPE / USD](https://basescan.org/address/0xB48ac6409C0c3718b956089b0fFE295A10ACDdad) | — | — | 1d 0h | ⚠️ error |
| [PHP / USD](https://basescan.org/address/0x0396000dc82bfAEe746A9Ac6dC69dAd3223Ca9c6) | — | — | 1d 0h | ⚠️ error |
| [POL / USD](https://basescan.org/address/0x5E988c11a4f92155C30D9fb69Ed75597f712B113) | — | — | 1d 0h | ⚠️ error |
| [pufETH / ETH Exchange Rate](https://basescan.org/address/0x69a1d14a4e58e97EDE8337DE61eEB2e4a55886E0) | — | — | 1d 0h | ⚠️ error |
| [RDNT / USD](https://basescan.org/address/0xEf2E24ba6def99B5e0b71F6CDeaF294b02163094) | — | — | 1d 0h | ⚠️ error |
| [Real Final Sales to Private Domestic Purchasers — Level](https://basescan.org/address/0x65623109aA4561AD3cfF503542083548CeD7e085) | — | — | 35d 0h | ⚠️ error |
| [Real Final Sales to Private Domestic Purchasers — Percent Change (Annual Rate)](https://basescan.org/address/0xe2b3688371130f333443428Cf03f27Ce0378F9dC) | — | — | 35d 0h | ⚠️ error |
| [Real GDP — Level](https://basescan.org/address/0x0df397aFE00085C138a99eFB39C498e08eB95aD1) | — | — | 35d 0h | ⚠️ error |
| [Real GDP — Percent Change (Annual Rate)](https://basescan.org/address/0xe0eda54fC1362C0d7d0ff855E4fCEA79916Fe094) | — | — | 35d 0h | ⚠️ error |
| [RETH / ETH](https://basescan.org/address/0xf397bF97280B488cA19ee3093E81C0a77F02e9a5) | — | — | 1d 0h | ⚠️ error |
| [rETH / ETH Exchange Rate](https://basescan.org/address/0x1E6A29666288a310326B37d823Fe4Ea3937424D2) | — | — | 1d 0h | ⚠️ error |
| [RLUSD / USD](https://basescan.org/address/0x900E653c6b25eCf1eF43525fcCC5263E654085cc) | — | — | 1d 0h | ⚠️ error |
| [RSETH / ETH](https://basescan.org/address/0xd7221b10FBBC1e1ba95Fd0B4D031C15f7F365296) | — | — | 1d 0h | ⚠️ error |
| [rsETH / ETH Exchange Rate](https://basescan.org/address/0x99DAf760d2CFB770cc17e883dF45454FE421616b) | — | — | 1d 0h | ⚠️ error |
| [rsETH / ETH Exchange Rate](https://basescan.org/address/0xAc0a5bB171350536207245afB0EB269b8195501B) | — | — | 1d 0h | ⚠️ error |
| [RSR / USD](https://basescan.org/address/0xAa98aE504658766Dfe11F31c5D95a0bdcABDe0b1) | — | — | 1d 0h | ⚠️ error |
| [rswETH / ETH Exchange Rate](https://basescan.org/address/0x97b770B0200CCe161907a9cbe0C6B177679f8F7C) | — | — | 1d 0h | ⚠️ error |
| [rwaUSD NAV](https://basescan.org/address/0xD8B5397eDE8B83553BdFCCAA496dd771c5336D37) | — | — | 1d 0h | ⚠️ error |
| [SAVUSD / AVUSD Exchange Rate](https://basescan.org/address/0xAc5287ad4B1629a88964085FDD1F7d45f8032D33) | — | — | 1d 0h | ⚠️ error |
| [sfrxETH-frxETH Exchange Rate](https://basescan.org/address/0x1Eba1d6941088c8FCE2CbcaC80754C77871aD093) | — | — | 1d 0h | ⚠️ error |
| [SGD / USD](https://basescan.org/address/0x81575495532fB311Efc5C993B612564274F0949b) | — | — | 1d 0h | ⚠️ error |
| [SHIB / USD](https://basescan.org/address/0xC8D5D660bb585b68fa0263EeD7B4224a5FC99669) | — | — | 1d 0h | ⚠️ error |
| [SNX / USD](https://basescan.org/address/0xe3971Ed6F1A5903321479Ef3148B5950c0612075) | — | — | 1d 0h | ⚠️ error |
| [SOL / USD](https://basescan.org/address/0xDa5Fd22F9382e57534fEdA4fF544878aa1cf401f) | — | — | 1d 0h | ⚠️ error |
| [SOL / USD](https://basescan.org/address/0x5D424D5a664a9f3c820F422297077d49877F9C93) | — | — | 1d 0h | ⚠️ error |
| [SolvBTC.BBN / SolvBTC Exchange Rate](https://basescan.org/address/0x67283A47E470afbCcc4aC74ccC32401a81027691) | — | — | 1d 0h | ⚠️ error |
| [STETH / ETH](https://basescan.org/address/0xf586d0728a47229e747d824a939000Cf21dEF5A0) | — | — | 1d 0h | ⚠️ error |
| [SUI / USD](https://basescan.org/address/0x491a921c41d6a97C57426E0c0108a231cd6E5f60) | — | — | 1d 0h | ⚠️ error |
| [SUPEROETHB / ETH](https://basescan.org/address/0x39C6E14CdE46D4FFD9F04Ff159e7ce8eC20E10B4) | — | — | 1d 0h | ⚠️ error |
| [SUSD.INFRA / USD.INFRA Exchange Rate](https://basescan.org/address/0x305E34a9B9D544d822E5BEF37A1d3427cB80cb35) | — | — | 1d 0h | ⚠️ error |
| [SUSDAI / USDAI Exchange Rate](https://basescan.org/address/0x1a42ec779Ed3e5249d9b83Ad6B51492953080Ad9) | — | — | 1d 0h | ⚠️ error |
| [sUSDe / USD](https://basescan.org/address/0x79cf4a31B29D69191f0b6E97916eB93FEB81E533) | — | — | 1d 0h | ⚠️ error |
| [sUSDe / USDe Exchange Rate](https://basescan.org/address/0xdEd37FC1400B8022968441356f771639ad1B23aA) | — | — | 1d 0h | ⚠️ error |
| [sUSDS / USDS Exchange Rate](https://basescan.org/address/0x906B24a339b848369B24Dc9Ed368b947fB9693bf) | — | — | 1d 0h | ⚠️ error |
| [sUSDz / USDz Exchange Rate](https://basescan.org/address/0xD89c7fFB39C44b17EAecd8717a75A36c19C07582) | — | — | 1d 0h | ⚠️ error |
| [swBTC / WBTC Exchange Rate](https://basescan.org/address/0xBD867487712ADeC5A59b9Ae475Ee942f652B4C91) | — | — | 1d 0h | ⚠️ error |
| [syrupUSDC-USDC Exchange Rate](https://basescan.org/address/0x311D3A3faA1d5939c681E33C2CDAc041FF388EB2) | — | — | 1d 0h | ⚠️ error |
| [SYZUSD / YZUSD Exchange Rate](https://basescan.org/address/0x3F9CEfb94A6443Eb5CdbF94927da8192a8793617) | — | — | 1d 0h | ⚠️ error |
| [TBTC / USD](https://basescan.org/address/0x6D75BFB5A5885f841b132198C9f0bE8c872057BF) | — | — | 1d 0h | ⚠️ error |
| [Tenbin Aggregated Off-Chain Reserves](https://basescan.org/address/0x7b1C8C60c05913aF3Aa21BaE3B32A02Ab4f39Bd3) | — | — | 1d 0h | ⚠️ error |
| [tETH / wstETH Exchange Rate](https://basescan.org/address/0x8004571d9f54dE016fc3D448e7AEe2d70947727A) | — | — | 1d 0h | ⚠️ error |
| [TETH Reserves](https://basescan.org/address/0x0b68ac37a1668DAaab1882543368E076C38C40e9) | — | — | 1d 0h | ⚠️ error |
| [TRUMP / USD](https://basescan.org/address/0x7bAfa1Af54f17cC0775a1Cf813B9fF5dED2C51E5) | — | — | 1d 0h | ⚠️ error |
| [TRY / USD](https://basescan.org/address/0x29413773e7CD4Dfd6Ad89a50887877b88a6C592C) | — | — | 1h 0m | ⚠️ error |
| [ultraETHs / ETH Exchange Rate](https://basescan.org/address/0xbb9786e37D54251477EbC1325b04ACdCA18C2254) | — | — | 1d 0h | ⚠️ error |
| [uniBTC / BTC Exchange Rate](https://basescan.org/address/0xbC7c5023eE571e4D9C4890C90a16be05c1EEf410) | — | — | 1d 0h | ⚠️ error |
| [USD / ARS](https://basescan.org/address/0x9eb8a54d0590798880C665C7A6d51B95f4078Ad7) | — | — | 1d 0h | ⚠️ error |
| [USD3 / USDC Exchange Rate](https://basescan.org/address/0xd5Fd5d3D0eF013c5E855b19a229436029500aBB9) | — | — | 1d 0h | ⚠️ error |
| [USDAI / USD](https://basescan.org/address/0xFCb2C36ac8A91cE9D3c94590ED239E1f683467fe) | — | — | 1d 0h | ⚠️ error |
| [USDC / USD](https://basescan.org/address/0x458138Fc0D67027E9A6778ef40a6ffC318c69061) | — | — | 1d 0h | ⚠️ error |
| [USDC / USD](https://basescan.org/address/0x7e860098F58bBFC8648a4311b374B1D669a2bc6B) | — | — | 1d 0h | ⚠️ error |
| [USDC / USD](https://basescan.org/address/0xd0Dc8c910565D94D408729D16bE5467B5d7633Ad) | — | — | 1d 0h | ⚠️ error |
| [USDe / USD](https://basescan.org/address/0x790181e93e9F4Eedb5b864860C12e4d2CffFe73B) | — | — | 1h 0m | ⚠️ error |
| [USDO Reserves](https://basescan.org/address/0x5218Ebeb96bD2bAFe21F9b143f5672552629ba79) | — | — | 1d 0h | ⚠️ error |
| [USDS / USD](https://basescan.org/address/0x2330aaE3bca5F05169d5f4597964D44522F62930) | — | — | 1d 0h | ⚠️ error |
| [USDT / USD](https://basescan.org/address/0xf19d560eB8d2ADf07BD6D13ed03e1D11215721F9) | — | — | 1d 0h | ⚠️ error |
| [USDT / USD](https://basescan.org/address/0xE6c6bf78308C46bad5Cae5D0ed44b36370b4B00d) | — | — | 1d 0h | ⚠️ error |
| [USDT / USD](https://basescan.org/address/0xE5fa3A4e4208858ADdf2CDb4e12651E89f1f1A70) | — | — | 1d 0h | ⚠️ error |
| [VIRTUAL / USD](https://basescan.org/address/0xEaf310161c9eF7c813A14f8FEF6Fb271434019F7) | — | — | 1d 0h | ⚠️ error |
| [VVV / USD](https://basescan.org/address/0xaABc55Ca55D70B034e4daA2551A224239890282F) | — | — | 1d 0h | ⚠️ error |
| [vyUSD-USD Exchange Rate](https://basescan.org/address/0x99C098FA069B120dd81E56c0f2178093cc7a851f) | — | — | 1h 0m | ⚠️ error |
| [WBTC / USD](https://basescan.org/address/0xCCADC697c55bbB68dc5bCdf8d3CBe83CdD4E071E) | — | — | 20m | ⚠️ error |
| [weETH / eETH Exchange Rate](https://basescan.org/address/0x35e9D7001819Ea3B39Da906aE6b06A62cfe2c181) | — | — | 1d 0h | ⚠️ error |
| [WEETH / EETH Exchange Rate](https://basescan.org/address/0xd71cdcAaea1Ce61146CD7257BE65412007a62819) | — | — | 1d 0h | ⚠️ error |
| [weETH / ETH](https://basescan.org/address/0xFC1415403EbB0c693f9a7844b92aD2Ff24775C65) | — | — | 1d 0h | ⚠️ error |
| [WELL / USD](https://basescan.org/address/0xc15d9944dAefE2dB03e53bef8DDA25a56832C5fe) | — | — | 1d 0h | ⚠️ error |
| [wOETH / OETH Exchange Rate](https://basescan.org/address/0xe96EB1EDa83d18cbac224233319FA5071464e1b9) | — | — | 1d 0h | ⚠️ error |
| [wrsETH-ETH Exchange Rate](https://basescan.org/address/0xe8dD07CCf5BC4922424140E44Eb970F5950725ef) | — | — | 1d 0h | ⚠️ error |
| [WSTETH / ETH](https://basescan.org/address/0x43a5C292A453A3bF3606fa856197f09D7B74251a) | — | — | 1d 0h | ⚠️ error |
| [WSTETH / STETH Exchange Rate](https://basescan.org/address/0xfd14a390149e23F972AbC9B7E31d3B1fdf508B38) | — | — | 1d 0h | ⚠️ error |
| [wstETH-stETH Exchange Rate](https://basescan.org/address/0xB88BAc61a4Ca37C43a3725912B1f472c9A5bc061) | — | — | 1d 0h | ⚠️ error |
| [wstUSR / stUSR Exchange Rate](https://basescan.org/address/0x0594c1a01375c1151c2ca78BE4870836EbFA9846) | — | — | 1d 0h | ⚠️ error |
| [XAG / USD](https://basescan.org/address/0x7dBC779B2A6F9B9AaB83a2dED78A2F7E9e203f0c) | — | — | 1d 0h | ⚠️ error |
| [XAU / USD](https://basescan.org/address/0x5213eBB69743b85644dbB6E25cdF994aFBb8cF31) | — | — | 1d 0h | ⚠️ error |
| [XDC / USD](https://basescan.org/address/0x237A94A589DD38DF7e50CeFDa0b8916a54d01ecC) | — | — | 4h 0m | ⚠️ error |
| [XGLD / XAUT Exchange Rate](https://basescan.org/address/0xDbc71D0ca5F37dB7A9a45E5c0C46FfFe5E7C24B5) | — | — | 1d 0h | ⚠️ error |
| [XRP / USD](https://basescan.org/address/0xF35059FB4471333F81E4F39fA40260FF53Dc340b) | — | — | 1d 0h | ⚠️ error |
| [XRP / USD](https://basescan.org/address/0x281F1D237Fa1382d96f7A4fd190500D182042e3b) | — | — | 1d 0h | ⚠️ error |
| [xSolvBTC NAV](https://basescan.org/address/0x17738F7dacFc1De7d06f22cC52211EBf68744dBA) | — | — | 1d 0h | ⚠️ error |
| [YBTC-BTC Exchange Rate](https://basescan.org/address/0x95Eba7bE2f755a298984bd714822994f1d4B6313) | — | — | 1d 0h | ⚠️ error |
| [YETH-ETH Exchange Rate](https://basescan.org/address/0xaE95742Cf839529798Bcd1610c6E0AFEBA0cBC03) | — | — | 1d 0h | ⚠️ error |
| [YFI / USD](https://basescan.org/address/0xD40e758b5eC80820B68DFC302fc5Ce1239083548) | — | — | 1d 0h | ⚠️ error |
| [ynETH / ETH Exchange Rate](https://basescan.org/address/0xb4482096e3cdE116C15fC0D700a73a58FEdeB8c0) | — | — | 1d 0h | ⚠️ error |
| [ynETHx / ETH Exchange Rate](https://basescan.org/address/0x4e7dB2f9a28348AB48a968dd4217D565D1F15Ba4) | — | — | 1d 0h | ⚠️ error |
| [yUSD / USD Exchange Rate](https://basescan.org/address/0xc1a849217F3BaB97F1a46b990e369D6705B4be96) | — | — | 1h 0m | ⚠️ error |
| [YZUSD / USD Exchange Rate](https://basescan.org/address/0x8fE0F94529Ed72b171ca29ca317abb80DB7D3f8c) | — | — | 1d 0h | ⚠️ error |
| [ZAR / USD](https://basescan.org/address/0x2ecc8A8B370fC6a217166b2782a35339bEBEe98B) | — | — | 1h 0m | ⚠️ error |
| [ZEC / USD](https://basescan.org/address/0x69e5BC4988a9AF30Ec827C5609c0D41028446ec0) | — | — | 1d 0h | ⚠️ error |
| [ZRO / USD](https://basescan.org/address/0xdc31a4CCfCA039BeC6222e20BE7770E12581bfEB) | — | — | 1d 0h | ⚠️ error |

</details>
<!-- report:end -->

## How a feed is judged

Each feed has a **heartbeat**: the longest Chainlink lets it go without an update (it also updates sooner when the price moves past
its deviation threshold). Feed list, heartbeats and market hours come from Chainlink's own feed directory, the source behind
[docs.chain.link](https://docs.chain.link/data-feeds/price-feeds/addresses?network=base).

| Status | Meaning |
| --- | --- |
| 🟢 ok | Updated within its heartbeat, plus 2% or two minutes of slack. |
| 🟡 late | Past its heartbeat, but by less than one more. |
| 🔴 stale | More than two heartbeats without an update. Do not trust it. |
| ⏸️ paused | A market-hours feed (FX, US equities, metals) past its heartbeat. Expected while that market is closed. |
| ⚠️ invalid | Price of zero or below, or a timestamp of zero or in the future. |
| ⚠️ error | The read failed. |

The **sequencer** line reads Chainlink's L2 Sequencer Uptime Feed for Base. Chainlink recommends that protocols reject prices while the
sequencer is down and for a grace period (often one hour) after it comes back.

## Use it in your code

The same checks, in Solidity:

```solidity
(, int256 answer, , uint256 updatedAt, ) = feed.latestRoundData();
require(answer > 0, "invalid price");
require(block.timestamp - updatedAt <= HEARTBEAT, "stale price");

(, int256 down, uint256 startedAt, , ) = sequencerFeed.latestRoundData();
require(down == 0, "sequencer down");
require(block.timestamp - startedAt > 1 hours, "sequencer grace period");
```

Or read the latest status straight from this repo:

```bash
curl -s https://raw.githubusercontent.com/bactory-tech/oracle-watch/main/data/status.json | jq '.counts'
```

## Run it yourself

```bash
git clone https://github.com/bactory-tech/oracle-watch && cd oracle-watch
npm install
npm run check          # updates README.md and data/
npm run check:strict   # also exits 1 when a feed is stale, invalid or unreadable
```

Set `BASE_RPC_URL` to use your own RPC. The [workflow](.github/workflows/watch.yml) runs `npm run check` every hour and commits
the result.

## License

MIT
