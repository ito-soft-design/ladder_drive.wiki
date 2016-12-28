## 5th to 7th bit

Specify a value type.

|7|6|5| |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:--|
|0|||Immediate value. 6-0bit|
|1|0|0|as a bit data|
|1|0|1|as a word data|
|1|1|0|as a double word data|
|1|1|1|as byte array|


## 4th bit

Specify a number length, which is followed next.

|4||
|:-:|:-:|
|0|8bit|
|1|16bit|

## 0 to 3rd bit

Specify a device type.

|3-2bit\1-0bit|11|10|01|00|
|:-:|:-:|:-:|:-:|:-:|
|00||M|Y|X|
|01|SC|L|T|C|
|10||D|TC|CC|
|11|SD|H|TS|CS|


[![https://gyazo.com/23edfaac11bff449d1008571101290bb](https://i.gyazo.com/23edfaac11bff449d1008571101290bb.png)](https://gyazo.com/23edfaac11bff449d1008571101290bb)


e.g.)

X0 => [80h 00h]

X100 => [90h 01h 00h]    # Big endian style

X100 => [90h 00h 01h]    # Little endian style

127 => [7fh]