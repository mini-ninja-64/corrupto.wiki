# Welcome to the corrupto wiki!

## Arguments:
#### Required:
* -i: Specify An Input File
* -o: Specify An Output File
* -s: Corruption Setting (Method)
* -n: Corruption Is Done Every Nth Byte Here You Specify N
* -a: How Much Change Should Be Done With The Corruption Setting

#### Optional:
* -x: Every Nth Byte Setting
* -r: Specify A Random Seed When Using The Random Every Nth Byte Setting

## Corruption Settings:
* wobble0-7: ```-s wobble0``` to ```-s wobble7```, wobble takes the surrounding bytes (-a amount away) and applies math operations to the byte at -n with them.
  * 0: Takes byte n+a away and adds it to byte at n, then takes byte at n-a and subtracts it from byte at n.

## Every Nth Byte Settings:
