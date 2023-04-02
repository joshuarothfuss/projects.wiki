I have a lot of Lithium Polymer batteries that have been used for remote control cars, airplanes, scooters, and other random projects along the way. To support this I have 3 100w chargers. During operation 1 failed.

## Tools/Skills Used
- Basic Hand tools
- Soldering Iron
- Fine Tip Wire Snips
- Mouser Electronics
- Soldering
- Electrical Analysis

## Troubleshooting
The charger could turn on, but as soon as you started a charging session it would lose power and restart. I took it apart to see what was going on. After observing 3 power cycles, I found an IC that smoked when attempting to charge. I googled the number on the IC and found out that it was actually a MOSFET. It was rated for 8amps at 5MHz. 

## Repairing
I removed the IC will the Wire Snips and soldered on a new MOSFET. Due to my use case for this charger specifically, I used a MOSFET rated for 50amps. The maximum switching rate for the MOSFET I used was significantly slower.

<img src="https://user-images.githubusercontent.com/111907274/229331072-17d5d741-c5b0-4cb3-a638-33c46c27b76b.JPG" width="200">
<img src="https://user-images.githubusercontent.com/111907274/229331175-7361fffa-7480-4cf3-b692-829c28d627aa.JPG" width="200">
<img src="https://user-images.githubusercontent.com/111907274/229331240-a643b8f1-6d61-4af8-84ef-a32452d5bbd3.png" width="155">

## Results
In the end the charger worked. Technically there is probably a performance prediction, in every application thus far it hasn't been noticeable.

<img src="https://user-images.githubusercontent.com/111907274/229331112-d2086575-67d2-45ad-840e-610b0ef23823.JPG" width="200">
<img src="https://user-images.githubusercontent.com/111907274/229331465-7049a69e-d996-4d00-9b22-6f1fc19ec680.jpg" width="179">