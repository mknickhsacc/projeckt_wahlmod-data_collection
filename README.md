# Data collection for Keyword spottin
  
### Dir structure  
Contains numberd dirs, each representing one persons  
Each Person holds:  
	- tp.txt -> holding gender and age of the person  
	- dirs for each keyword: an, aus, kalt, warm, wasser, other  
	- each keyword/dir comes in a verrauscht and unverrauscht version  
	- each keyword dir contains a number of collected sampels  
  
Each Sample holds:  
	- aud_buf 2s 22050Hz 3Byte sample size containing the spoken word  
	- mel_buf generated mel spectrum of aud_buf  
	- status.json mel_buf type info + device state at recording finish time  
  
Also holds  
- other: audio sampels to train an other label  
- wasser_rauschen: running water background noise  


