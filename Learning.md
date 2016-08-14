This is a diary of my learning process. I have few goals aside from mathematics: 
1. Cryptology
2. Japanese
3. Stochastic calculus and finance 
4. Applied mathematics (Numerical and computational)

# Cryptology

Computer:
* 1 byte=8 bits

Computation speed: 
* A year: 3*10^7 sec
* Number of Electrons in universe: 10^90
* Life of universe: 1.4*10^10 years=4.2*10^17 sec

* Titan: 10^15/sec

* Square a k-digit number n: k^2=(log_10n)^2 
* Factor a number n: n^1/2

Key space:
* Primes: 4*10^97 primes less than 10^100
* Simple substitution: 26!~4*10^26
* DES: 2^56~7.2*10^16
* AES: 2^256~     , GF(2^8)=Z_2[X]/(X^8+X^4+X^3+X+1)



## Applied Cryptanalysis: Breaking Ciphers in the Real World (M. Stamp\ R. Low)
1. Classic Ciphers: Statistical\frequency attack of Babbage and Kasiski (to substitution and Vigenere ciphers), Friedman's Index of Coincidence, and birthday attacks (to discrete logs). 
2. German Enigma: Analyse the key space

## Introdution to Cryptography with Coding Theory (2nd Ed. W. Trappe\ L. Washington)
1. Secure Communication (Chapter 1)
   * Public key methods are used only for small amounts of data due to computational cost. 
   * DES: IBM, 1975, Block/Key=64/56 bits, 2^56~7.2*10^16 
   * AES: Originally named Rijndael, 1998, Block/Key=128/128,192,256 bits

2. Classical Cryptosystems (Chapter 2)
  * Shift: Caeser  
  * Block: Vigenere, Hill; Statistical\frequency attack of Babbage and Kasiski
  * Substitution: Utilize the linguistic structure and frequency count, Sherlock Holmes
  * Playfair and ADFGX: WWI, British and Germans, 1854 by Charles Wheatstone
Claude Shannon, 1949: Diffusion and confusion are important in crypto to hinder statistical analysis.
  * Diffusion: Change a character of the plaintext should change several of the ciphertext. 
  * Confusion: Tke key does not relate in a simply way to the ciphertext.

3. Number Theory (Chapter 3)
  * Chinese reminder theorem
  * Fermat Little Theorem, Euler's Theorem
  * Legengre symbol => Jacobi symbol => Hilbert symbol

4. DES (Chapter 4)
  * DES: Horst Feistel, IBM, 1975, Block/Key=64/56 bits, 2^56~7.2*10^16 
  * Differential cryptanalysis: for 3 rounds and 4 rounds
  * Modes of operations: ECB, CBC, CFB (errors propagate), OFB (easy to garble), CTR
  * Attack: Distributive computation (parallel computing!, 1997-1998), custom architecture, , programmable logic arrays(?)
  * Double DES: key=2^57 (not 2^112) via Meet-in-the-middle Attacks
  * Triple DES: key=2^112 (This still exists!)
  * DESX: Rivest.

## Password Security
  * One-way function: dictionary attack, salt
  * Unix: 8 password => (*7 ASCII) 56 bits DES key => 25 rounds DES (Belief: This is one-way!)

5. AES (Chapter 5)
  * AES: Rijndael, 1998, Block/Key=128/128,192,256 bits, (deploy on 2000)

## Pseudo-random generator 
  * One-way function: DES, SHA (Secure Hash Algorithm, for Open SSL)
  * Number theory: BBS (Blum-Blum-Shub, i.e. quadratic residue generatormou)



# Cryptology in Taiwan
[陳君明](http://www.math.ntu.edu.tw/people/bio.php?PID=67), NTU: 密碼學

[楊一帆(Yi-Fan Yang)](http://www.math.nctu.edu.tw/faculty/faculty_content.php?S_ID=30&SC_ID=1), NCTU: 數論與密碼學

[沈淵源(Yuan-Yuan Shen)](http://web.thu.edu.tw/billshen/www/), THU: 代數、數論、密碼學

[賴溪松](http://office.ee.ncku.edu.tw/nckueechinese/professor/T304-laihcs/T0000000c.htm), NCKU: 密碼學、資訊安全、改錯碼、通訊系統

[曾育民(Y.M. Tseng)](https://cc2.ncue.edu.tw/~ymtseng/), NCUE: 密碼學、資訊科學

[張真誠](http://msn.iecs.fcu.edu.tw/~ccc/index.php), FCU\NTHU: 台灣密碼學之父, 密碼與網路安全

[姚期智 (CC Yao)](https://www.csie.ntu.edu.tw/people/bio.php?PID=104), NTU-CS: 演算法分析、計算理論、密碼學、量子運算

[蕭旭君 (Hsu-Chun Hsiao)](http://www.csie.ntu.edu.tw/~hchsiao/), NTU-CS: 網路安全、應用密碼學、高可得性之未來網路(Network security, anonymity and privacy, and applied cryptography)

[鄭振牟 Chen-Mou (Doug) Cheng](http://www.ee.ntu.edu.tw/profile?id=754), NTU-EE: 密碼硬體暨嵌入式系統

[吳宗成(Tzong-Chen Wu)](http://security.cs.ntust.edu.tw), NTUST-CS: 電腦密碼學與資訊安全、資料庫設計、資料工程

[許富皓(Fu-Hau Hsu)](http://staff.csie.ncu.edu.tw/hsufh/), NCU: System security、web security、network security、 cellular phone security

[左瑞麟(Raylin Tso)](http://www.cs.nccu.edu.tw/~raylin/index.htm), NCCU: 密碼學、資訊安全、網路安全

[張隆紋(Long-Wen Chang)](http://www.cs.nthu.edu.tw/~lchang/), NTHU-CS: 量子計算、量子密碼學、量子演算法 

[孫宏民](http://www.cs.nthu.edu.tw/people/faculty/faculty_all.html), NTHU-CS: 資訊安全、密碼學、網路安全、資料壓縮 

[黃稚存(Chih-Tsun Huang)](http://nthucad.cs.nthu.edu.tw/~cthuang/), NTHU-CS: 密碼晶片系統設計、矽智財與晶片

[官大智(D. J. Guan)](http://guan.cse.nsysu.edu.tw), NSYSU: 演算法、組合數學、密碼學

[范俊逸](http://www.cse.nsysu.edu.tw/chinese/person.htm), NSYSU: 電子付款、應用密碼、安全工程、電子商務

[王旭正(Shiun-Jeng Wang)](https://sites.google.com/site/iccltogether/), CPU-IM: Information Security、資訊密碼暨決策管理實驗室(ICCL)

[張克章](http://im.cgu.edu.tw/files/15-1055-7576,c3985-1.php?Lang=zh-tw), CGU: 資訊安全政策、應用密碼學、電子商務、資訊管理, 網路安全與應用實驗室

[許建隆](http://im.cgu.edu.tw/files/15-1055-7571,c3985-1.php?Lang=zh-tw), CGU: 智慧家庭、行動商務、電腦與通訊安全、資訊安全、應用密碼學、健康照護、數位版權管理、自動辨識技術、數位鑑識, 行動商務系統實驗室(Lab. of Ubiquitous Security and Applications)

[蘇品長](http://www.ndmc.ndu.edu.tw/mediafile/954005/fdownload/27/14/2015-6-3-9-4-38-14-nf1.pdf), NDU: 

[課程三：密碼學](http://www.math.sinica.edu.tw/www/student/student.jsp?CAT=Mg==), Sinica:

[第26屆全國資安會議-亞洲大學](https://confsysts.ccs.asia.edu.tw/cisc2016/index)

# 科普書
[認識密碼學的第一本書](http://www.books.com.tw/products/0010666250)