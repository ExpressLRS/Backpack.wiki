SPI 24-bit LSB first

Pin 1 CLK
Pin 2 MOSI (DAT)
Pin 3 CS (active low)

First 24 bits = 0x000110
Second 24 bits = freq (from table below)
| BAND | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | 4C151 | 4C391 | 4D1F1 | 4E031 | 4E291 | 4F0D1 | 4F331 | 50171 |
| R | 503B1 | 51211 | 52051 | 522B1 | 530F1 | 53351 | 54191 | 543F1 |
| F | 520D1 | 52211 | 52351 | 53091 | 531D1 | 53311 | 54051 | 54191 |
| E | 512B1 | 51171 | 51031 | 502F1 | 541F1 | 54331 | 55071 | 551B1 |
| B | 52071 | 52191 | 522D1 | 523F1 | 53131 | 53251 | 53391 | 540B1 |
| A | 540B1 | 53371 | 53231 | 530F1 | 523B1 | 52271 | 52131 | 513F1 |

If you just send 0x000110
Then it switches from Mix to Diversity and vice-versa

The command/data from the goggles is first sent to the left bay, then the right bay.