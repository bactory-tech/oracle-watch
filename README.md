# oracle-watch

DeFi protocols, lending markets and AI agents on Base trust Chainlink prices. When a feed stops updating, or the Base sequencer goes
down, a protocol that does not check can liquidate, mint or trade on an old price. This repo checks every feed every hour and
publishes the result below, in [`data/status.json`](data/status.json) and in [`data/history.csv`](data/history.csv).

Built by [Bactory](https://bactory.tech), whose [AgentGuard](https://github.com/bactory-tech/bactory) refuses any agent action
when the price is not fresh. [GitHub](https://github.com/bactory-tech) · [X](https://x.com/bactorydottech)

## Live report

<!-- report:start -->
**Last check:** 2026-12-06 07:18 UTC · block [66755556](https://basescan.org/block/66755556) · 196 feeds

**Base sequencer:** 🟢 up since 2026-06-26 (162d 14h)

| 🟢 ok | ⏸️ paused | 🟡 late | 🔴 stale | ⚠️ invalid | ⚠️ error |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 174 | 19 | 0 | 1 | 0 | 2 |

### Needs attention

| Feed | Status | Age | Heartbeat | Note |
| --- | --- | ---: | ---: | --- |
| [dlcBTC Proof of Reserves](https://basescan.org/address/0x30A76F4E688Cf52f4A06D7AAd987A7037f3Ae6f7) | ⚠️ error | — | 1d 0h | read failed |
| [iBTC Proof of Reserves](https://basescan.org/address/0x7FCED5198e43ec93Ef2179DFC70a8dcf494DcB80) | ⚠️ error | — | 1d 0h | read failed |
| [ARSx Proof of Reserves](https://basescan.org/address/0x4F2fe331C8EB0fb8A84A4d893C87Cf28A36Ab093) | 🔴 stale | 22d 6h | 1d 0h | more than two heartbeats without an update |

### Closest to their heartbeat

| Feed | Age | Heartbeat | Used |
| --- | ---: | ---: | ---: |
| [USDe / USD](https://basescan.org/address/0x790181e93e9F4Eedb5b864860C12e4d2CffFe73B) | 57m | 1h 0m | 96% |
| [EURC / USD](https://basescan.org/address/0x9867186e52d2F1C2c565CDA6E747101Fa56501e0) | 56m | 1h 0m | 95% |
| [LBTC / BTC](https://basescan.org/address/0x1E6c22AAA11F507af12034A5Dc4126A6A25DC8d2) | 21h 20m | 1d 0h | 89% |
| [RSETH / ETH](https://basescan.org/address/0xd7221b10FBBC1e1ba95Fd0B4D031C15f7F365296) | 20h 53m | 1d 0h | 87% |
| [wstETH-stETH Exchange Rate](https://basescan.org/address/0xB88BAc61a4Ca37C43a3725912B1f472c9A5bc061) | 18h 55m | 1d 0h | 79% |

<details><summary><b>All 196 feeds</b></summary>

| Feed | Value | Age | Heartbeat | Status |
| --- | ---: | ---: | ---: | --- |
| [AAVE / USD](https://basescan.org/address/0x65B5d02E1Fff839b8B67Fa26F8540e5f11454316) | 77.9011 | 27m | 1d 0h | 🟢 ok |
| [AAVE / USD](https://basescan.org/address/0x3d6774EF702A10b20FCa8Ed40FC022f7E4938e07) | 77.9327 | 26m | 1d 0h | 🟢 ok |
| [AAVE Network Emergency Count (Base)](https://basescan.org/address/0xd9c5B59A913d75AC44EB51b7E0F3f5B58816ECAc) | 0 | 15h 55m | 1d 0h | 🟢 ok |
| [ADA / USD](https://basescan.org/address/0x5299a0e1e79BaebA0EAB96C10727DF35489aAA38) | 0.12260376 | 2m | 1d 0h | 🟢 ok |
| [ADA / USD](https://basescan.org/address/0xf4DF589BeAbE63fEF977c73b9150BD2bdA1e346C) | 0.12247918 | 2m | 1d 0h | 🟢 ok |
| [AERO / USD](https://basescan.org/address/0x4EC5970fC728C5f65ba413992CD5fF6FD70fcfF0) | 0.31181037 | 1h 5m | 1d 0h | 🟢 ok |
| [AMP / USD](https://basescan.org/address/0x1688e4B274a4CC9fD398EbA6Ae4dfb6528A9D2bc) | 0.0004327 | 13m | 1d 0h | 🟢 ok |
| [APT / USD](https://basescan.org/address/0x88a98431C25329AA422B21D147c1518b34dD36F4) | 0.33553651 | 3m | 1d 0h | 🟢 ok |
| [APXUSD / USD Exchange Rate](https://basescan.org/address/0x2B5f2D558BEb94d2FE5D97f53b564B5e17715c39) | 0.887536 | 10h 41m | 1d 0h | 🟢 ok |
| [ARKB Reserves](https://basescan.org/address/0xB366E8Efb9661323ff477CedF70f55F897D6cFeA) | 26,418.47 | 9h 8m | 1d 0h | 🟢 ok |
| [ARS / USD](https://basescan.org/address/0xaf992a6ad37b4878cF9c31f082B178860e268cE3) | 0.00056264 | 1h 13m | 1d 0h | 🟢 ok |
| [ARSx Proof of Reserves](https://basescan.org/address/0x4F2fe331C8EB0fb8A84A4d893C87Cf28A36Ab093) | 1,117,397.17 | 22d 6h | 1d 0h | 🔴 stale |
| [AUD / USD](https://basescan.org/address/0x46e51B8cA41d709928EdA9Ae43e42193E6CDf229) | 0.6584 | 2m | 1d 0h | 🟢 ok |
| [AVAX / USD](https://basescan.org/address/0xE70f2D34Fd04046aaEC26a198A35dD8F2dF5cd92) | 5.4141 | 2h 16m | 1d 0h | 🟢 ok |
| [AVNT / USD](https://basescan.org/address/0x50997b806B574501cC34a2a6d845e4dc1Bd9Aa8c) | 0.04624677 | 4m | 1d 0h | 🟢 ok |
| [AXL / USD](https://basescan.org/address/0x676C4C6C31D97A5581D3204C04A8125B350E2F9D) | 0.02251335 | 4m | 1d 0h | 🟢 ok |
| [BNB / USD](https://basescan.org/address/0x4b7836916781CAAfbb7Bd1E5FDd20ED544B453b1) | 435.0127 | 17m | 1d 0h | 🟢 ok |
| [BRL / USD](https://basescan.org/address/0x0b0E64c05083FdF9ED7C5D3d8262c4216eFc9394) | 0.17535169 | 15m | 1h 0m | 🟢 ok |
| [BTC / USD](https://basescan.org/address/0x32F587986D3fb47601157c19615d568BeD0BCabc) | 43,670.37 | 1m | 20m | 🟢 ok |
| [BTC / USD](https://basescan.org/address/0xC01502b887D09B0f329981764268fC32a94cB453) | 43,657.59 | 28s | 20m | 🟢 ok |
| [BTC / USD](https://basescan.org/address/0x8D9e0911A532e2a3C005667B475E6F9742355f2b) | 43,681.75 | 1m | 20m | 🟢 ok |
| [CAD / USD](https://basescan.org/address/0xA840145F87572E82519d578b1F36340368a25D5d) | 0.70250125 | 34m | 1h 0m | 🟢 ok |
| [cbBTC / USD](https://basescan.org/address/0x07DA0E54543a844a80ABE69c8A12F22B3aA59f9D) | 43,655.56 | 3m | 20m | 🟢 ok |
| [CBBTC / USD](https://basescan.org/address/0x10509b4053385b49145Fab2D6B1c58e96Eac5b79) | 43,655.37 | 3m | 1d 0h | 🟢 ok |
| [cbBTC Reserves](https://basescan.org/address/0x0F8E057D1D7b282EF968D26E9cB432617dF52519) | 106,085.91 | 3h 46m | 1d 0h | 🟢 ok |
| [CBDOGE / USD](https://basescan.org/address/0x95051De9Db5Cac61682f64505006f2991dEaB3c2) | 0.04580152 | 2m | 1d 0h | 🟢 ok |
| [CBETH / ETH](https://basescan.org/address/0x806b4Ac04501c29769051e42783cF04dCE41440b) | 1.1398 | 7h 45m | 1d 0h | 🟢 ok |
| [CBETH / USD](https://basescan.org/address/0xd7818272B9e248357d13057AAb0B417aF31E817d) | 1,587.66 | 2m | 20m | 🟢 ok |
| [cbETH-ETH Exchange Rate](https://basescan.org/address/0x868a501e68F3D1E89CfC0D22F6b22E8dabce5F04) | 1.1456 | 16h 34m | 1d 0h | 🟢 ok |
| [CBXRP / USD](https://basescan.org/address/0xEEe1a9D5A0C36d99972C057Cb959267e88Ab9160) | 0.7404303 | 2h 43m | 1d 0h | 🟢 ok |
| [ccUSDC / USDC Exchange Rate](https://basescan.org/address/0x1Bb54D3d4edBB52B83BC89Da5B176Facc90D46bc) | 1.156 | 7h 1m | 1d 0h | 🟢 ok |
| [CHF / USD](https://basescan.org/address/0x3A1d6444fb6a402470098E23DaD0B7E86E14252F) | 1.1734 | 17h 45m | 1d 0h | 🟢 ok |
| [Coinbase AAPL](https://basescan.org/address/0x787f13dEa48Db0897CbCDD985de77809D837F988) | 346.1331 | 1d 12h | 1d 0h | ⏸️ paused |
| [Coinbase AMD / USD](https://basescan.org/address/0xCF5fc199F6Fd382c06268Eb68205C134E533baF1) | 442.961 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase AMZN](https://basescan.org/address/0x06A8E4b3aBB3B7543d8396FB2B763d22820cB295) | 252.44 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase ANT / USD](https://basescan.org/address/0xeEDc7412E991a3F2BD693eb2aC7fB0F27d4660dA) | 125.32 | 1d 6h | 1d 0h | ⏸️ paused |
| [Coinbase COIN](https://basescan.org/address/0x408e44f504A7371a345F03a73dDC96A4b48e8aa7) | 88.72 | 1d 6h | 1d 0h | ⏸️ paused |
| [Coinbase CRCL](https://basescan.org/address/0x0231cF2635D1E17bB5c2462cc7504Ba1fBd61f33) | 43.335 | 1d 6h | 1d 0h | ⏸️ paused |
| [Coinbase GOOGL](https://basescan.org/address/0x5bF49E0ffA937CE2FfF033c739aD7C634c4D34F2) | 282.3164 | 1d 8h | 1d 0h | ⏸️ paused |
| [Coinbase GOOGL (24/7)](https://basescan.org/address/0xdD9b9EC942477AA672a15adF91AC5089BD86cD85) | 281.7846 | 12h 43m | 1d 0h | 🟢 ok |
| [Coinbase INTC](https://basescan.org/address/0xAB657C39bac0D5886250D70849e2E3E008F2EECB) | 57.185 | 1d 8h | 1d 0h | ⏸️ paused |
| [Coinbase META](https://basescan.org/address/0x6526aE6797A76123638b863AeE4dD27Ba4E4b27D) | 617.8098 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase MSFT](https://basescan.org/address/0xeB10A6c9aa7E537aEd766C08c35Dae35B321b18c) | 447.855 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase MSTR](https://basescan.org/address/0xB3cE282CD188b35DA0E38D8Bc7d58e33173D202a) | 61.105 | 1d 6h | 1d 0h | ⏸️ paused |
| [Coinbase NFLX / USD](https://basescan.org/address/0x47B87f45bD4b579c39384BfDEc9B22aF43946E23) | 57.73 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase NOW / USD](https://basescan.org/address/0x5DC18AD2c67B136f56B17352fFEC2B7685691269) | 83.7 | 1d 8h | 1d 0h | ⏸️ paused |
| [Coinbase NVDA](https://basescan.org/address/0x04689a41629776563E6822F76f2e57D148d28513) | 134.0795 | 1d 8h | 1d 0h | ⏸️ paused |
| [Coinbase NVDA (24/7)](https://basescan.org/address/0x48D9731AF6cc55b879FE76a4Bd1A6c2C0bDaf944) | 134.3524 | 3h 37m | 1d 0h | 🟢 ok |
| [Coinbase ORCL / USD](https://basescan.org/address/0xA38eE6B67F266FdAcAcf7555226C792c75104687) | 96.6289 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase PLTR / USD](https://basescan.org/address/0xe4A7ae370fbaed5B05F9bA1af56D2B5E10c8A0a5) | 174.84 | 1d 7h | 1d 0h | ⏸️ paused |
| [Coinbase SNDK](https://basescan.org/address/0x388b0dC46C0Fb05A74BeE0994fa5b02c6Fcca2eA) | 789.96 | 1d 6h | 1d 0h | ⏸️ paused |
| [Coinbase SPCX](https://basescan.org/address/0x6A634B235903C4ad6376892180d6fF8612e3Fa68) | 130.41 | 1d 6h | 1d 0h | ⏸️ paused |
| [Coinbase TSLA](https://basescan.org/address/0xFaf869185383a24F8cb00e27BdA6b63B9905DCb4) | 405.884 | 1d 8h | 1d 0h | ⏸️ paused |
| [Coinbase TSLA (24/7)](https://basescan.org/address/0xa5Ccd0315346b9A8A1D0AFEcD7Cc4e820e405e96) | 407.5158 | 13h 15m | 1d 0h | 🟢 ok |
| [Coinshift USPC Reserves](https://basescan.org/address/0xE1F1011D0043392174bF95F0725130E870AbACaa) | 34,807,935.06 | 17h 1m | 1d 0h | 🟢 ok |
| [COMP / USD](https://basescan.org/address/0x9DDa783DE64A9d1A60c49ca761EbE528C35BA428) | 11.0333 | 4m | 1d 0h | 🟢 ok |
| [CUSHY NAV](https://basescan.org/address/0x4f24d357baA4039d3e3392be1eA78B4B60284782) | 103.026 | 12h 35m | 1d 0h | 🟢 ok |
| [DAI / USD](https://basescan.org/address/0x591e79239a7d679378eC8c847e5038150364C78F) | 1.0001 | 9h 44m | 1d 0h | 🟢 ok |
| [DEGEN / USD](https://basescan.org/address/0xE62BcE5D7CB9d16AB8b4D622538bc0A50A5799c2) | 0.00049877 | 1h 6m | 1d 0h | 🟢 ok |
| [dlcBTC Proof of Reserves](https://basescan.org/address/0x30A76F4E688Cf52f4A06D7AAd987A7037f3Ae6f7) | — | — | 1d 0h | ⚠️ error |
| [DOGE / USD](https://basescan.org/address/0x249d22434438889106DbB59a576a1787b115E52d) | 0.04582789 | 3m | 1d 0h | 🟢 ok |
| [DOGE / USD](https://basescan.org/address/0x304adeae3041d6D0745249FD4583e8C542De67d6) | 0.04578142 | 4m | 1d 0h | 🟢 ok |
| [ETH / USD](https://basescan.org/address/0x50015f8b17fb2C290Dde41fDc246ed0dcEE93a8b) | 1,391.24 | 1m | 20m | 🟢 ok |
| [ETH / USD](https://basescan.org/address/0x5731Ae06077c79A3B292498940211E0aE7130bd3) | 1,390.38 | 49s | 20m | 🟢 ok |
| [ETH / USD](https://basescan.org/address/0xa4250cE1aA15Ff4cb5E5a8655293b65694e436Ed) | 1,391.24 | 1m | 20m | 🟢 ok |
| [EUR / USD](https://basescan.org/address/0xc91D87E81faB8f93699ECf7Ee9B44D11e1D53F0F) | 1.0827 | 26m | 1h 0m | 🟢 ok |
| [EURC / USD](https://basescan.org/address/0x9867186e52d2F1C2c565CDA6E747101Fa56501e0) | 1.0787 | 56m | 1h 0m | 🟢 ok |
| [EURC / USD](https://basescan.org/address/0xDAe398520e2B67cd3f27aeF9Cf14D93D927f8250) | 1.0778 | 15h 35m | 1d 0h | 🟢 ok |
| [EURC / USD](https://basescan.org/address/0xa25cBF938Ace4b219a9d012971c7b4e898EF6c68) | 1.078 | 15h 37m | 1d 0h | 🟢 ok |
| [ezETH / ETH Exchange Rate](https://basescan.org/address/0xC4300B7CF0646F0Fe4C5B2ACFCCC4dCA1346f5d8) | 1.0909 | 16h 35m | 1d 0h | 🟢 ok |
| [EZETH / ETH Exchange Rate](https://basescan.org/address/0x442f870a32Ea74C1A4630f7Dc357F8aBd552eF37) | 1.0909 | 10h 34m | 1d 0h | 🟢 ok |
| [FRNT Proof of Reserves](https://basescan.org/address/0xB93901c344325f89630C56458eD1dD27a76a2FCd) | 968,051.85 | 18h 45m | 1d 0h | 🟢 ok |
| [GBP / USD](https://basescan.org/address/0xCceA6576904C118037695eB71195a5425E69Fa15) | 1.2987 | 17h 14m | 1d 0h | 🟢 ok |
| [GHO / USD](https://basescan.org/address/0x1B5FEF61Ff9B690364359b03cC07E060b12Bd3C1) | 0.999494 | 10h 34m | 1d 0h | 🟢 ok |
| [GHO / USD](https://basescan.org/address/0x42868EFcee13C0E71af89c04fF7d96f5bec479b0) | 0.99943567 | 16h 17m | 1d 0h | 🟢 ok |
| [GLDY Reserves](https://basescan.org/address/0xf488FA1B4Ac8210bf0b2d212176ca28c48F86708) | 3,803.97 | 5h 59m | 1d 0h | 🟢 ok |
| [HASTRAAUTO-WYLDS Exchange Rate](https://basescan.org/address/0x8171a7b9c323518eAEeE98C479C332D01adEe33d) | 1.0407 | 11h 17m | 1d 0h | 🟢 ok |
| [HASTRAPRIME / WYLDS Exchange Rate](https://basescan.org/address/0x6E6F7EA83Ff6DBF0e2b4527624f1D024d79E5e0d) | 1.0744 | 11h 16m | 1d 0h | 🟢 ok |
| [HASTRASMB-WYLDS Exchange Rate](https://basescan.org/address/0x59Cb875d5D5580f4F646701F014a020cd9b37EbC) | 1.0168 | 11h 17m | 1d 0h | 🟢 ok |
| [hBTC Reserves](https://basescan.org/address/0x7F137ff2C90880c5f23222eaa60A278B7D6a5308) | 215.5047 | 16h 10m | 1d 0h | 🟢 ok |
| [HOME / USD](https://basescan.org/address/0x121934C415937863d64ef93436169444633EE0d8) | 0.00310001 | 11m | 1d 0h | 🟢 ok |
| [HYPE / USD](https://basescan.org/address/0xEdB56c5DE751eD3182DDa337f7d9ab33cf091DcA) | 59.246 | 34s | 1d 0h | 🟢 ok |
| [iBTC Proof of Reserves](https://basescan.org/address/0x7FCED5198e43ec93Ef2179DFC70a8dcf494DcB80) | — | — | 1d 0h | ⚠️ error |
| [IDR / USD](https://basescan.org/address/0x05A6cF213EcC5501A11a08EBefA4A8a60313ef97) | 0.00005436 | 22m | 1h 0m | 🟢 ok |
| [inETH / ETH Exchange Rate](https://basescan.org/address/0x83ac12dBb5Bd7Fa597ab2FFEc9F2F13DeDdFe163) | 1.0402 | 16h 30m | 1d 0h | 🟢 ok |
| [instETH / ETH Exchange Rate](https://basescan.org/address/0x9C6BF4884Ff0c7873652F7d5142FA3b9859a526D) | 1.0909 | 16h 4m | 1d 0h | 🟢 ok |
| [JITOSOL / USD](https://basescan.org/address/0x0ca181015d21A5ed19baFC17F2138883C2b16D54) | 76.8948 | 58m | 1d 0h | 🟢 ok |
| [JITOSOL-SOL Calculated](https://basescan.org/address/0x4b28dFaF2aCaF982524a75409Ab59DFf85942Ad7) | 1.3152 | 15h 59m | 1d 0h | 🟢 ok |
| [LBTC / BTC](https://basescan.org/address/0x1E6c22AAA11F507af12034A5Dc4126A6A25DC8d2) | 1.0023 | 21h 20m | 1d 0h | 🟢 ok |
| [LBTC / BTC Exchange Rate](https://basescan.org/address/0xBf4892f41c753c5E1b03e8a7B425bd2679a6C224) | 1.0066 | 10h 34m | 1d 0h | 🟢 ok |
| [LBTC / USD](https://basescan.org/address/0x9e07546c9Fe8868855CD04B26051a26D1599E270) | 43,788.72 | 35m | 1d 0h | 🟢 ok |
| [LINK / ETH](https://basescan.org/address/0xc5E65227fe3385B88468F9A01600017cDC9F3A12) | 0.00528405 | 1h 11m | 1d 0h | 🟢 ok |
| [LINK / USD](https://basescan.org/address/0x17CAb8FE31E32f08326e5E27412894e49B0f9D65) | 7.3476 | 37m | 1d 0h | 🟢 ok |
| [LTC / USD](https://basescan.org/address/0xa03A14F790eb8F5Ff73227278a3bb6eDE57Dc8c9) | 32.6945 | 47m | 1d 0h | 🟢 ok |
| [MAMO / USD](https://basescan.org/address/0xeF7541b388a77C1709a3d44BfBfC5c1ED3F0Ac94) | 0.0035421 | 35m | 1d 0h | 🟢 ok |
| [MEW / USD](https://basescan.org/address/0x9FB8b5A4b3FE655564f0c76616ae79DE90Cc7382) | 0.00024331 | 7m | 1d 0h | 🟢 ok |
| [MLN / USD](https://basescan.org/address/0x122b5334A8b55861dBc6729c294451471FbF318D) | 0.86961362 | 7m | 1d 0h | 🟢 ok |
| [MOG / USD](https://basescan.org/address/0x4aeb6D15769EaD32D0c5Be2940F40c7CFf53801d) | 0.00000007 | 3m | 1d 0h | 🟢 ok |
| [MORPHO / USD](https://basescan.org/address/0xe95e258bb6615d47515Fc849f8542dA651f12bF6) | 1.2372 | 2m | 1d 0h | 🟢 ok |
| [MXN / USD](https://basescan.org/address/0xb87Eba1aF247453930B71B87e948049882B1A95e) | 0.05056916 | 2h 8m | 1d 0h | 🟢 ok |
| [MXN / USD](https://basescan.org/address/0x9e8Ee77c76d4fa41306056D1C3196AF5da1600bd) | 0.050551 | 23m | 1h 0m | 🟢 ok |
| [NGN / USD](https://basescan.org/address/0xdfbb5Cbc88E382de007bfe6CE99C388176ED80aD) | 0.00072792 | 40m | 1h 0m | 🟢 ok |
| [nvHOME NAV](https://basescan.org/address/0xfa2343eAbf72E25AA01d954C2234e063e1a349f7) | 1.0108 | 10h 45m | 1d 0h | 🟢 ok |
| [NZD / USD](https://basescan.org/address/0x06bdFe07E71C476157FC025d3cCD4BBe08e83EF9) | 0.537965 | 17h 0m | 1d 0h | 🟢 ok |
| [OP / USD](https://basescan.org/address/0x3E3A6bD129A63564FE7abde85FA67c3950569060) | 0.0617914 | 2m | 1d 0h | 🟢 ok |
| [OUSD / USD](https://basescan.org/address/0xa718561C4592217b9fa301ADdD183FE4F347E096) | 0.99973001 | 16h 2m | 1d 0h | 🟢 ok |
| [PAXG / USD](https://basescan.org/address/0xd49c546D32D5472a7F7704EC183128512a1B2fcb) | 3,749.27 | 6h 43m | 1d 0h | 🟢 ok |
| [PCE Price Index — Level](https://basescan.org/address/0x18A3fcA54FaC5B05837205bA4b823fc56191F793) | 132.703 | 10d 17h | 35d 0h | 🟢 ok |
| [PCE Price Index — Percent Change (Annual Rate)](https://basescan.org/address/0x2a18E2d46Cb067b69e0759dB39b16597fC42D962) | 2.1 | 2d 18h | 35d 0h | 🟢 ok |
| [PEPE / USD](https://basescan.org/address/0xB48ac6409C0c3718b956089b0fFE295A10ACDdad) | 0.00000319 | 2m | 1d 0h | 🟢 ok |
| [PHP / USD](https://basescan.org/address/0x0396000dc82bfAEe746A9Ac6dC69dAd3223Ca9c6) | 0.01561012 | 3h 59m | 1d 0h | 🟢 ok |
| [POL / USD](https://basescan.org/address/0x5E988c11a4f92155C30D9fb69Ed75597f712B113) | 0.058664 | 2h 16m | 1d 0h | 🟢 ok |
| [pufETH / ETH Exchange Rate](https://basescan.org/address/0x69a1d14a4e58e97EDE8337DE61eEB2e4a55886E0) | 1.0782 | 16h 2m | 1d 0h | 🟢 ok |
| [RDNT / USD](https://basescan.org/address/0xEf2E24ba6def99B5e0b71F6CDeaF294b02163094) | 0.00027721 | 1h 57m | 1d 0h | 🟢 ok |
| [Real Final Sales to Private Domestic Purchasers — Level](https://basescan.org/address/0x65623109aA4561AD3cfF503542083548CeD7e085) | 21,735.42 | 10d 17h | 35d 0h | 🟢 ok |
| [Real Final Sales to Private Domestic Purchasers — Percent Change (Annual Rate)](https://basescan.org/address/0xe2b3688371130f333443428Cf03f27Ce0378F9dC) | 5.8 | 10d 17h | 35d 0h | 🟢 ok |
| [Real GDP — Level](https://basescan.org/address/0x0df397aFE00085C138a99eFB39C498e08eB95aD1) | 24,665.2 | 10d 17h | 35d 0h | 🟢 ok |
| [Real GDP — Percent Change (Annual Rate)](https://basescan.org/address/0xe0eda54fC1362C0d7d0ff855E4fCEA79916Fe094) | 4.3 | 10d 17h | 35d 0h | 🟢 ok |
| [RETH / ETH](https://basescan.org/address/0xf397bF97280B488cA19ee3093E81C0a77F02e9a5) | 1.1384 | 2h 18m | 1d 0h | 🟢 ok |
| [rETH / ETH Exchange Rate](https://basescan.org/address/0x1E6A29666288a310326B37d823Fe4Ea3937424D2) | 1.1772 | 48m | 1d 0h | 🟢 ok |
| [RLUSD / USD](https://basescan.org/address/0x900E653c6b25eCf1eF43525fcCC5263E654085cc) | 0.99994869 | 16h 23m | 1d 0h | 🟢 ok |
| [RSETH / ETH](https://basescan.org/address/0xd7221b10FBBC1e1ba95Fd0B4D031C15f7F365296) | 1.0807 | 20h 53m | 1d 0h | 🟢 ok |
| [rsETH / ETH Exchange Rate](https://basescan.org/address/0x99DAf760d2CFB770cc17e883dF45454FE421616b) | 1.0859 | 16h 16m | 1d 0h | 🟢 ok |
| [rsETH / ETH Exchange Rate](https://basescan.org/address/0xAc0a5bB171350536207245afB0EB269b8195501B) | 1.0859 | 10h 34m | 1d 0h | 🟢 ok |
| [RSR / USD](https://basescan.org/address/0xAa98aE504658766Dfe11F31c5D95a0bdcABDe0b1) | 0.00096922 | 9h 45m | 1d 0h | 🟢 ok |
| [rswETH / ETH Exchange Rate](https://basescan.org/address/0x97b770B0200CCe161907a9cbe0C6B177679f8F7C) | 1.0842 | 18h 6m | 1d 0h | 🟢 ok |
| [rwaUSD NAV](https://basescan.org/address/0xD8B5397eDE8B83553BdFCCAA496dd771c5336D37) | 1 | 14h 30m | 1d 0h | 🟢 ok |
| [SAVUSD / AVUSD Exchange Rate](https://basescan.org/address/0xAc5287ad4B1629a88964085FDD1F7d45f8032D33) | 1.2218 | 15h 45m | 1d 0h | 🟢 ok |
| [sfrxETH-frxETH Exchange Rate](https://basescan.org/address/0x1Eba1d6941088c8FCE2CbcaC80754C77871aD093) | 1.1762 | 16h 20m | 1d 0h | 🟢 ok |
| [SGD / USD](https://basescan.org/address/0x81575495532fB311Efc5C993B612564274F0949b) | 0.77185826 | 16h 48m | 1d 0h | 🟢 ok |
| [SHIB / USD](https://basescan.org/address/0xC8D5D660bb585b68fa0263EeD7B4224a5FC99669) | 0.00000302 | 2m | 1d 0h | 🟢 ok |
| [SNX / USD](https://basescan.org/address/0xe3971Ed6F1A5903321479Ef3148B5950c0612075) | 0.10857785 | 4m | 1d 0h | 🟢 ok |
| [SOL / USD](https://basescan.org/address/0xDa5Fd22F9382e57534fEdA4fF544878aa1cf401f) | 58.57 | 1h 0m | 1d 0h | 🟢 ok |
| [SOL / USD](https://basescan.org/address/0x5D424D5a664a9f3c820F422297077d49877F9C93) | 58.5627 | 59m | 1d 0h | 🟢 ok |
| [SolvBTC.BBN / SolvBTC Exchange Rate](https://basescan.org/address/0x67283A47E470afbCcc4aC74ccC32401a81027691) | 1 | 16h 5m | 1d 0h | 🟢 ok |
| [STETH / ETH](https://basescan.org/address/0xf586d0728a47229e747d824a939000Cf21dEF5A0) | 0.99259022 | 16h 14m | 1d 0h | 🟢 ok |
| [SUI / USD](https://basescan.org/address/0x491a921c41d6a97C57426E0c0108a231cd6E5f60) | 0.56688633 | 2m | 1d 0h | 🟢 ok |
| [SUPEROETHB / ETH](https://basescan.org/address/0x39C6E14CdE46D4FFD9F04Ff159e7ce8eC20E10B4) | 0.99889598 | 16h 18m | 1d 0h | 🟢 ok |
| [SUSD.INFRA / USD.INFRA Exchange Rate](https://basescan.org/address/0x305E34a9B9D544d822E5BEF37A1d3427cB80cb35) | 1.0176 | 12h 57m | 1d 0h | 🟢 ok |
| [SUSDAI / USDAI Exchange Rate](https://basescan.org/address/0x1a42ec779Ed3e5249d9b83Ad6B51492953080Ad9) | 1.1306 | 12h 1m | 1d 0h | 🟢 ok |
| [sUSDe / USD](https://basescan.org/address/0x79cf4a31B29D69191f0b6E97916eB93FEB81E533) | 1.2605 | 4h 13m | 1d 0h | 🟢 ok |
| [sUSDe / USDe Exchange Rate](https://basescan.org/address/0xdEd37FC1400B8022968441356f771639ad1B23aA) | 1.2618 | 16h 36m | 1d 0h | 🟢 ok |
| [sUSDS / USDS Exchange Rate](https://basescan.org/address/0x906B24a339b848369B24Dc9Ed368b947fB9693bf) | 1.1187 | 16h 14m | 1d 0h | 🟢 ok |
| [sUSDz / USDz Exchange Rate](https://basescan.org/address/0xD89c7fFB39C44b17EAecd8717a75A36c19C07582) | 1.2914 | 16h 38m | 1d 0h | 🟢 ok |
| [swBTC / WBTC Exchange Rate](https://basescan.org/address/0xBD867487712ADeC5A59b9Ae475Ee942f652B4C91) | 1 | 16h 5m | 1d 0h | 🟢 ok |
| [syrupUSDC-USDC Exchange Rate](https://basescan.org/address/0x311D3A3faA1d5939c681E33C2CDAc041FF388EB2) | 1.1966 | 16h 10m | 1d 0h | 🟢 ok |
| [SYZUSD / YZUSD Exchange Rate](https://basescan.org/address/0x3F9CEfb94A6443Eb5CdbF94927da8192a8793617) | 1.1007 | 16h 6m | 1d 0h | 🟢 ok |
| [TBTC / USD](https://basescan.org/address/0x6D75BFB5A5885f841b132198C9f0bE8c872057BF) | 43,705.69 | 2m | 1d 0h | 🟢 ok |
| [Tenbin Aggregated Off-Chain Reserves](https://basescan.org/address/0x7b1C8C60c05913aF3Aa21BaE3B32A02Ab4f39Bd3) | 280,465.14 | 9h 23m | 1d 0h | 🟢 ok |
| [tETH / wstETH Exchange Rate](https://basescan.org/address/0x8004571d9f54dE016fc3D448e7AEe2d70947727A) | 1.0083 | 18h 51m | 1d 0h | 🟢 ok |
| [TETH Reserves](https://basescan.org/address/0x0b68ac37a1668DAaab1882543368E076C38C40e9) | 5,145.07 | 9h 11m | 1d 0h | 🟢 ok |
| [TRUMP / USD](https://basescan.org/address/0x7bAfa1Af54f17cC0775a1Cf813B9fF5dED2C51E5) | 0.7346 | 3m | 1d 0h | 🟢 ok |
| [TRY / USD](https://basescan.org/address/0x29413773e7CD4Dfd6Ad89a50887877b88a6C592C) | 0.019625 | 12m | 1h 0m | 🟢 ok |
| [ultraETHs / ETH Exchange Rate](https://basescan.org/address/0xbb9786e37D54251477EbC1325b04ACdCA18C2254) | 1 | 16h 41m | 1d 0h | 🟢 ok |
| [uniBTC / BTC Exchange Rate](https://basescan.org/address/0xbC7c5023eE571e4D9C4890C90a16be05c1EEf410) | 1.03 | 13h 57m | 1d 0h | 🟢 ok |
| [USD / ARS](https://basescan.org/address/0x9eb8a54d0590798880C665C7A6d51B95f4078Ad7) | 1,772.85 | 9h 22m | 1d 0h | 🟢 ok |
| [USDAI / USD](https://basescan.org/address/0xFCb2C36ac8A91cE9D3c94590ED239E1f683467fe) | 0.99974357 | 16h 8m | 1d 0h | 🟢 ok |
| [USDC / USD](https://basescan.org/address/0x458138Fc0D67027E9A6778ef40a6ffC318c69061) | 0.99977345 | 10h 35m | 1d 0h | 🟢 ok |
| [USDC / USD](https://basescan.org/address/0x7e860098F58bBFC8648a4311b374B1D669a2bc6B) | 0.99989397 | 18h 11m | 1d 0h | 🟢 ok |
| [USDC / USD](https://basescan.org/address/0xd0Dc8c910565D94D408729D16bE5467B5d7633Ad) | 0.99979062 | 10h 34m | 1d 0h | 🟢 ok |
| [USDe / USD](https://basescan.org/address/0x790181e93e9F4Eedb5b864860C12e4d2CffFe73B) | 0.99919547 | 57m | 1h 0m | 🟢 ok |
| [USDO Reserves](https://basescan.org/address/0x5218Ebeb96bD2bAFe21F9b143f5672552629ba79) | 12,167,465.21 | 4h 25m | 1d 0h | 🟢 ok |
| [USDS / USD](https://basescan.org/address/0x2330aaE3bca5F05169d5f4597964D44522F62930) | 0.99981279 | 16h 35m | 1d 0h | 🟢 ok |
| [USDT / USD](https://basescan.org/address/0xf19d560eB8d2ADf07BD6D13ed03e1D11215721F9) | 0.99889348 | 18h 12m | 1d 0h | 🟢 ok |
| [USDT / USD](https://basescan.org/address/0xE6c6bf78308C46bad5Cae5D0ed44b36370b4B00d) | 0.99856525 | 10h 34m | 1d 0h | 🟢 ok |
| [USDT / USD](https://basescan.org/address/0xE5fa3A4e4208858ADdf2CDb4e12651E89f1f1A70) | 0.99855125 | 10h 34m | 1d 0h | 🟢 ok |
| [VIRTUAL / USD](https://basescan.org/address/0xEaf310161c9eF7c813A14f8FEF6Fb271434019F7) | 0.26058113 | 2m | 1d 0h | 🟢 ok |
| [VVV / USD](https://basescan.org/address/0xaABc55Ca55D70B034e4daA2551A224239890282F) | 23.5602 | 2m | 1d 0h | 🟢 ok |
| [vyUSD-USD Exchange Rate](https://basescan.org/address/0x99C098FA069B120dd81E56c0f2178093cc7a851f) | 0.923628 | 23m | 1h 0m | 🟢 ok |
| [WBTC / USD](https://basescan.org/address/0xCCADC697c55bbB68dc5bCdf8d3CBe83CdD4E071E) | 43,702.63 | 2m | 20m | 🟢 ok |
| [weETH / eETH Exchange Rate](https://basescan.org/address/0x35e9D7001819Ea3B39Da906aE6b06A62cfe2c181) | 1.1097 | 16h 24m | 1d 0h | 🟢 ok |
| [WEETH / EETH Exchange Rate](https://basescan.org/address/0xd71cdcAaea1Ce61146CD7257BE65412007a62819) | 1.1097 | 10h 34m | 1d 0h | 🟢 ok |
| [weETH / ETH](https://basescan.org/address/0xFC1415403EbB0c693f9a7844b92aD2Ff24775C65) | 1.1056 | 4h 40m | 1d 0h | 🟢 ok |
| [WELL / USD](https://basescan.org/address/0xc15d9944dAefE2dB03e53bef8DDA25a56832C5fe) | 0.00119552 | 1m | 1d 0h | 🟢 ok |
| [wOETH / OETH Exchange Rate](https://basescan.org/address/0xe96EB1EDa83d18cbac224233319FA5071464e1b9) | 1.1752 | 16h 25m | 1d 0h | 🟢 ok |
| [wrsETH-ETH Exchange Rate](https://basescan.org/address/0xe8dD07CCf5BC4922424140E44Eb970F5950725ef) | 1.0859 | 16h 17m | 1d 0h | 🟢 ok |
| [WSTETH / ETH](https://basescan.org/address/0x43a5C292A453A3bF3606fa856197f09D7B74251a) | 1.2474 | 10h 33m | 1d 0h | 🟢 ok |
| [WSTETH / STETH Exchange Rate](https://basescan.org/address/0xfd14a390149e23F972AbC9B7E31d3B1fdf508B38) | 1.2511 | 10h 34m | 1d 0h | 🟢 ok |
| [wstETH-stETH Exchange Rate](https://basescan.org/address/0xB88BAc61a4Ca37C43a3725912B1f472c9A5bc061) | 1.2511 | 18h 55m | 1d 0h | 🟢 ok |
| [wstUSR / stUSR Exchange Rate](https://basescan.org/address/0x0594c1a01375c1151c2ca78BE4870836EbFA9846) | 1.133 | 16h 12m | 1d 0h | 🟢 ok |
| [XAG / USD](https://basescan.org/address/0x7dBC779B2A6F9B9AaB83a2dED78A2F7E9e203f0c) | 46.228 | 11h 13m | 1d 0h | 🟢 ok |
| [XAU / USD](https://basescan.org/address/0x5213eBB69743b85644dbB6E25cdF994aFBb8cF31) | 3,794.59 | 11h 53m | 1d 0h | 🟢 ok |
| [XDC / USD](https://basescan.org/address/0x237A94A589DD38DF7e50CeFDa0b8916a54d01ecC) | 0.02459493 | 8m | 4h 0m | 🟢 ok |
| [XGLD / XAUT Exchange Rate](https://basescan.org/address/0xDbc71D0ca5F37dB7A9a45E5c0C46FfFe5E7C24B5) | 1.0142 | 11h 39m | 1d 0h | 🟢 ok |
| [XRP / USD](https://basescan.org/address/0xF35059FB4471333F81E4F39fA40260FF53Dc340b) | 0.7409117 | 1h 53m | 1d 0h | 🟢 ok |
| [XRP / USD](https://basescan.org/address/0x281F1D237Fa1382d96f7A4fd190500D182042e3b) | 0.7409117 | 1h 53m | 1d 0h | 🟢 ok |
| [xSolvBTC NAV](https://basescan.org/address/0x17738F7dacFc1De7d06f22cC52211EBf68744dBA) | 1 | 16h 19m | 1d 0h | 🟢 ok |
| [YBTC-BTC Exchange Rate](https://basescan.org/address/0x95Eba7bE2f755a298984bd714822994f1d4B6313) | 1.0115 | 16h 23m | 1d 0h | 🟢 ok |
| [YETH-ETH Exchange Rate](https://basescan.org/address/0xaE95742Cf839529798Bcd1610c6E0AFEBA0cBC03) | 0.94664621 | 16h 35m | 1d 0h | 🟢 ok |
| [YFI / USD](https://basescan.org/address/0xD40e758b5eC80820B68DFC302fc5Ce1239083548) | 1,337 | 4m | 1d 0h | 🟢 ok |
| [ynETH / ETH Exchange Rate](https://basescan.org/address/0xb4482096e3cdE116C15fC0D700a73a58FEdeB8c0) | 1.0828 | 10h 3m | 1d 0h | 🟢 ok |
| [ynETHx / ETH Exchange Rate](https://basescan.org/address/0x4e7dB2f9a28348AB48a968dd4217D565D1F15Ba4) | 1.1017 | 46m | 1d 0h | 🟢 ok |
| [yUSD / USD Exchange Rate](https://basescan.org/address/0xc1a849217F3BaB97F1a46b990e369D6705B4be96) | 0.998454 | 36m | 1h 0m | 🟢 ok |
| [ZAR / USD](https://basescan.org/address/0x2ecc8A8B370fC6a217166b2782a35339bEBEe98B) | 0.05739671 | 21m | 1h 0m | 🟢 ok |
| [ZEC / USD](https://basescan.org/address/0x69e5BC4988a9AF30Ec827C5609c0D41028446ec0) | 817.429 | 2m | 1d 0h | 🟢 ok |
| [ZRO / USD](https://basescan.org/address/0xdc31a4CCfCA039BeC6222e20BE7770E12581bfEB) | 0.70186091 | 1m | 1d 0h | 🟢 ok |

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
