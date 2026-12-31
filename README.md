# Achroma

Achroma is a wireless reversible split keyboard with 36 keys that is powered by ZMK. It uses a nine!nano v2 replica from aliexpress. There are two versions of Achroma, the Choc/Choc_v2 compatible one, and the MX compatible one! This is still a work in progress. Theres only a case for the MX version. But there are two different pcb designs based on which one you want to use. Here is the ZMK source files: https://github.com/XinyiC222/zmk-achroma-config. I made this after seeing countless split keyboard builds that people where making online and I wanted to join in on the fun! To use it you just have to turn on both the battery switches at the same time(click the reset button next to it at the same time if they're not recognizing each other). The pcb is designed in kicad and the case is modeled in Fusion360. For my build, I made the MX version(the most updated). If you would like to make your own follow my mini guide below! I suggest making the MX version since that is the version that has been tested. Feel free to try out the Choc version if that suits your preferences. Thank you in advance for noticing my work!

<h2>DEMO!</h2>
I'm still getting used to the mapping but here is a video of me testing the keyboard out.
https://youtu.be/5gmmvx37Jx8

<img width="432" height="392" alt="Screenshot 2026-08-30 at 11 56 21 AM" src="https://github.com/user-attachments/assets/f6918ed5-c05c-42d6-a021-438333500752" /> (MX version)

<img width="1280" height="960" alt="IMG_4141 Large" src="https://github.com/user-attachments/assets/c8c3afc1-5a60-4043-aa8c-c575511eb11d" />
<img width="1280" height="960" alt="IMG_4137 Large" src="https://github.com/user-attachments/assets/032fe33f-7f71-402c-906b-df5012d2df52" />
<img width="1280" height="960" alt="IMG_4142 Large" src="https://github.com/user-attachments/assets/0b067e80-e569-41fb-85f1-435e248a6ca5" />
<img width="1280" height="960" alt="IMG_4133 Large" src="https://github.com/user-attachments/assets/c5c5ab03-890e-4b5f-b6cc-ebee015fa1ca" />
<img width="1280" height="960" alt="IMG_4135 Large" src="https://github.com/user-attachments/assets/56befa4f-ac91-4845-b7a8-8f2f53a212f4" />
<img width="4032" height="3024" alt="IMG_4194" src="https://github.com/user-attachments/assets/821febaf-5923-488b-af7d-49c53dbba826" />
<img width="4032" height="3024" alt="IMG_4191" src="https://github.com/user-attachments/assets/dee06ce6-e256-4ef8-9f28-ada3a25035dc" />




<h1>Keymap</h1>
<img width="905" height="424" alt="Screenshot 2026-12-30 at 1 25 41 AM" src="https://github.com/user-attachments/assets/4e2cbbd5-0358-4329-8a0f-f33891e0aa6b" />
<img width="893" height="432" alt="Screenshot 2026-12-30 at 1 25 48 AM" src="https://github.com/user-attachments/assets/e2515ef5-59bb-4b27-98a8-32fc21aa46be" />
<img width="895" height="419" alt="Screenshot 2026-12-30 at 1 25 55 AM" src="https://github.com/user-attachments/assets/9a9d74b7-e223-4ac2-bebe-fa45a166271b" />
<img width="877" height="422" alt="Screenshot 2026-12-30 at 1 26 01 AM" src="https://github.com/user-attachments/assets/a85541f9-cda1-4af4-9b80-3db0a8cd7b53" />
<img width="889" height="416" alt="Screenshot 2026-12-30 at 1 26 07 AM" src="https://github.com/user-attachments/assets/a3c07a83-be02-41eb-8a64-ab343467478d" />
<img width="893" height="422" alt="Screenshot 2026-12-30 at 1 26 13 AM" src="https://github.com/user-attachments/assets/9b515e58-40e7-473e-b8f3-ec633a6650db" />
<img width="883" height="417" alt="Screenshot 2026-12-30 at 1 26 21 AM" src="https://github.com/user-attachments/assets/e6d39b8c-8fe9-450a-ba4e-4a56aa0faa6a" />

<h1>Resources</h1>
<h3>Footprints and References:</h3>

https://github.com/piit79/42keebs-kicad

https://flatfootfox.com/ergogen-part6-reversible-split/

https://github.com/kata0510/Lily58 (this has a great footprint library!)

https://github.com/aroum/PNCATEHO (reversible Choc footprints that fits both versions!)

<h3>Tools</h3>

https://www.keyboard-layout-editor.com/

https://nickcoutsos.github.io/keymap-editor/

https://github.com/adamws/kicad-kbplacer

[Fusion360](https://www.autodesk.com/products/fusion-360/overview?mktvar002=5022374%7CSEM%7C16456115465%7C%7C&utm_source=GGL&utm_medium=SEM&utm_campaign=GGL_D-M_Fusion-360_AMER_US_eComm_SEM_BR_NEW_EX_0064_5022374_PerformanceMax-Fusion&utm_id=5022374&utm_term=&mktvar002=5022374%7CSEM%7C16456115465%7C6443607811%7C&utm_source=GGL&utm_medium=SEM&utm_campaign=GGL_D-M_All-Products_AMER_US_eComm_SEM_BR_NEW_EX_0064_5022374_PerformanceMax&utm_term=&gad_source=1&gad_campaignid=16456117136&gbraid=0AAAAADx7pE1vLZ3bsPLsek03yCy9aDfwG&gclid=CjwKCAiA9NLZBhBGEiwAQgKKcpYOnDNc2dwCmHXNPpYOW3eZhMLDYLMm_LhdfyARLaqtAsQ2qA28whoCmT0QAvD_BwE)

[Kicad](https://www.kicad.org/download/)

<h1>Mini Guide/ My Process</h1>

Before starting, you should have already made some kind of electronic project prior to this. It would come off easier if you've designed a pcb before. Reading guides you find online can be super helpful. there are many resources that I didn't link but anything online is helpful. 

1. I first researched and wrote down what I wanted this project to look like at the end. Do I want it to be low profile or MX? Do I want this to be reversible? How much money do I want to spend on this? Do I want to make a custom layout, or do I want to use an existing one? Wireless? etc.
2. I ended up choosing to making my own layout and use ZMK for wireless. So I went ahead and looked for reversible footprints to use. I also wanted to use a battery for it. I then went into keyboard layout editor and made my desired layout.( I only made the left side first)
3. Then I created the schematics in kicad. It included a jst pin, a reversible nice!nano, choc/mx switches, LED, slide switch, and a reset button.
4. then using the .json file from the layout I made in keyboard layout editor and the kbplacer, I organized the keys for the left split.
5. spent a lot of time between editing the schematics, the pcb, and testing new footprint libraries. After a ton of trial and error I made the general layout I wanted.  <img width="669" height="581" alt="Screenshot 2026-08-14 at 11 48 46 PM" src="https://github.com/user-attachments/assets/d9c77be9-3df2-45ad-8046-b5981d78f557" />

6. Exported the gerber files and imported them into jlc pcb.
7. I then added 3d models to each of the footprints and import it into fusion to make the case(MX only) <img width="725" height="637" alt="Screenshot 2026-08-16 at 12 56 51 PM" src="https://github.com/user-attachments/assets/c5be81e1-61a5-4ea5-bbf2-6614a139f221" />

8. I looked for components in aliexpress
9. Then I started reading through how to set up ZMK and made the firmware using github actions.
10. After receiving your own version of the pcb, start soldering the components together. One thing to remember is that the right side of the keyboard has thier microcontroller flipped(upside down). 
11. After you assemble the pcb and have printed the case out, use a M2 heat insert on all the holes in the case(4 total). Then place the pcb on top and use a M2 screw to tighten it in place.
12. Once you've build the physical item, flash the firmware into the devices. You can learn more about it in the [ZMK docs](https://zmk.dev/docs/features/split-keyboards). If you'll like to use the firmware provided, please head to the Firmware folder to download what I have for both the left and the right side. If you would like make your own mapping, you may use [this](https://nickcoutsos.github.io/keymap-editor/) editor to update it.(upload the .json file in Project Files as a custom keyboard and copy the .keymap into it)
<img width="438" height="331" alt="Screenshot 2026-08-30 at 11 56 32 AM" src="https://github.com/user-attachments/assets/852533ed-ffd5-4c57-a3a8-59d902e629e9" />

<h1>Schematic</h1>
<img width="781" height="489" alt="Screenshot 2026-09-01 at 12 18 42 PM" src="https://github.com/user-attachments/assets/9c151edd-c996-4d7d-88f3-e99ec2bb097b" />

<h1>PCB</h1>
<img width="697" height="619" alt="Screenshot 2026-09-01 at 12 19 13 PM" src="https://github.com/user-attachments/assets/731080f0-56e3-42e8-a729-d18db2552c62" />
<img width="718" height="523" alt="Screenshot 2026-09-01 at 12 19 52 PM" src="https://github.com/user-attachments/assets/d003cbd7-0e88-4ff0-929a-9da6e15d31fd" />
<img width="689" height="604" alt="Screenshot 2026-09-01 at 12 19 33 PM" src="https://github.com/user-attachments/assets/57204159-df68-4dba-b66e-cddc072c63d5" />
<img width="735" height="573" alt="Screenshot 2026-09-01 at 12 20 06 PM" src="https://github.com/user-attachments/assets/01d836ae-e534-4e7c-9256-959e7f269abb" />


<h1>BOM</h1>

| Item | Purpose | Price | Quantity | Source |
| :--- | :--- | :--- | :--- | :--- |
| Nice!Nano V2.0 | Micro controller | $1.95 | 1 | [Aliexpress](https://www.aliexpress.com/item/3256812809465916.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%2010.84%21USD%203.25%21%21USD%203.25%21%21%21%402101dedf17882176157074667e0e98%2112000059988282797%21ct%21US%217294405090%21%211%210%21) |
| Nice!Nano V2.0 | Micro controller | $2.81 | 1 | [Aliexpress](https://www.aliexpress.com/item/3256807196955871.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%202.81%21USD%202.64%21%21USD%202.64%21%21%21%402101dedf17882176246834968e0e98%2112000047100969961%21ct%21US%217294405090%21%211%210%21) |
| M2 6mm screws | securing the pcb | $1.37 | x10 | [Aliexpress](https://www.aliexpress.com/item/3256807033160325.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%201.37%21USD%201.37%21%21USD%201.37%21%21%21%402101dedf17882176157074667e0e98%2112000039933522857%21ct%21US%217294405090%21%211%210%21) |
| M2xL3xOD3.2 heat inserts | for the screws | $0.99 | x10 | [Aliexpress](https://www.aliexpress.com/item/3256806651793931.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%203.08%21USD%200.99%21%21USD%200.99%21%21%21%402101dedf17882176157074667e0e98%2112000038467725083%21ct%21US%217294405090%21%211%210%21) |
| Gateron Milky Switches | switches | $6.91 | x36 | [Aliexpress](https://www.aliexpress.com/item/3256803874880557.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%207.35%21USD%206.91%21%21USD%206.91%21%21%21%402101dedf17882176157074667e0e98%2112000027903926419%21ct%21US%217294405090%21%211%210%21) |
| SK6812 MINI-E RGB | RGB | $3.61 | x36 | [Aliexpress](https://www.aliexpress.com/item/3256807677321116.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%203.61%21USD%203.61%21%21USD%203.61%21%21%21%402101dedf17882176246834968e0e98%2112000042594617264%21ct%21US%217294405090%21%211%210%21) |
| Hotswap Sockets | sockets for switches | $1.33 | x36 | [Aliexpress](https://www.aliexpress.com/item/3256807045726008.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%202.66%21USD%201.33%21%21USD%201.33%21%21%21%402101dedf17882176157074667e0e98%2112000039893759771%21ct%21US%217294405090%21%211%210%21) |
| Horizontal Microswitch | reset button | $2.04 | x2 | [Aliexpress](https://www.aliexpress.com/item/3256806318779497.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%202.04%21USD%202.04%21%21USD%202.04%21%21%21%402101dedf17882176246834968e0e98%2112000037444053760%21ct%21US%217294405090%21%211%210%21) |
| PH 2.0 Horizontal Header Socket | for the battery | $1.80 | x2 | [Aliexpress](https://www.aliexpress.com/item/3256808824951678.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%201.80%21USD%201.80%21%21USD%201.80%21%21%21%402101dedf17882176293735149e0e98%2112000047583383492%21ct%21US%217294405090%21%211%210%21&pdp_ext_f=%7B%22cart2PdpParams%22%3A%7B%22pdpBusinessMode%22%3A%22retail%22%7D%7D) |
| SS12D00G3 Toggle Switch | battery on/off | $0.92 | x2 | [Aliexpress](https://www.aliexpress.com/item/3256808561935510.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%200.92%21USD%200.92%21%21USD%200.92%21%21%21%402101dedf17882176319215275e0e98%2112000046504078875%21ct%21US%217294405090%21%211%210%21) |
| IN4148 SOD-123 | diodes | $2.08 | x36 | [Aliexpress](https://www.aliexpress.com/item/2255800498728983.html?spm=a2g0o.cart.0.0.564238daJS0mQo&mp=1&pdp_npi=6%40dis%21USD%21USD%202.08%21USD%202.08%21%21USD%202.08%21%21%21%402101dedf17882176365865480e0e98%2112000037997014577%21ct%21US%217294405090%21%211%210%21) |
| 401030 3.7V 110mAh Polymer Lithium Battery | Battery | $9.72 | x2 | [Aliexpress](https://www.aliexpress.us/item/3256811360999976.html?mp=1&pdp_npi=6@dis!USD!USD+11.30!USD+9.72!!USD+9.72!!!@210328df17882265747402256e0fd1!12000055885084344!ct!US!7294405090!!1!0!&gatewayAdapt=glo2usa) |
| Case | cover | | x2 | 3d Printed |
| PCB | connect everything together | $9.60 | x2 | JLCPCB |
| **Aliexpress Subtotal** | | **$36.66** | | |
| **JLC Subtotal** | | **$9.60** | | |
| **shipping+tax** | | **+$12.24** | | |
| **Total:** | | **$58.50** | | |

## Credits
<div align="center">
  
  [![kicad](https://img.shields.io/badge/Designed%20in-Kicad-00578F?style=for-the-badge&logo=Kicad&logoColor=white)](https://kicad.org)
  [![Fusion 360](https://img.shields.io/badge/CAD%20in-Fusion%20360-orange?style=for-the-badge&logo=autodesk&logoColor=white)](https://www.autodesk.com/products/fusion-360)
  
</div>
