This is my favorite project so far. Originally I didn't want a scooter, but as I walked up to 20 minutes to and from class every day, the idea became more attractive. I am currently building Version 3. Below is the process of how the scooter was developed. 

## Tools/Skills Used
- Basic Hand Tools
- MIG Welding
- Breadboards
- Fusion 360 (Design and Simulation)
- platformIO
- Angle Iron
- Band Saw
- Drill Press w/ milling clamp
- Drill/Impact Driver
- Oxy-Acetylene Torch
- Deburrer
- VESC
- ESP 32
- SendCutSend

## Version 0 
I wanted a transportation device that would preserve kinetic energy. The picture "Huffy" Scooter is what was used. It was a great scooter, but it would take 10 minutes to get to class and I would be drenched in sweat upon arrival.

<img src="https://user-images.githubusercontent.com/111907274/229555191-281bebea-d970-4955-b5a1-78e592e3a694.png" height="200">

## Version 1
This was to improve upon the previous version by adding a motor.
- **Hardware**

    Due to my electrical background in RC cars and planes, I turned to what I knew first. I used a 8s 1275Kv motor and 200amp ESC, both made by Traxxas. Gearing was necessary to make this useful. 2 pillow-block bearings, a 10mm steel rod, rack and pinion, and 2 sprockets. I also used square aluminum tubing, 2 10 inch wheels. 3/16x1 inch steel bar, disc brake caliper, assortment of bolts, servo wire, 8-gauge wire, arduino nano, throttle lever, brake lever, and brake cable.
- **Construction**
    I started by using some the steel to make trailing arms and front forks. All cuts were made with an angle grinder. The drive line was a little harder to make, and took a majority of the build time. Then it needed a battery box, which was added on the underside.

<img src="https://user-images.githubusercontent.com/111907274/229561221-126f6920-9e00-401b-bf11-0b4c569b2d97.png" height="300">
<img src="https://user-images.githubusercontent.com/111907274/229561352-0789be07-358b-465a-ba6b-8dd959c6b965.png" height="300">
<img src="https://user-images.githubusercontent.com/111907274/229561603-8077c047-7b57-416e-8a3c-29e17675cf49.png" height="270">

- **Results**
    By the end a had an electric scooter that technically worked. It was loaded with issues, the biggest one was the gearing was loud, and a high failure point. The RC parts just couldn't handle real use. The flex in the plate that I mounted the motor and gears to also deformed to much and cause chain derailment, and gear striping.
<img src="https://user-images.githubusercontent.com/111907274/229561861-64bee3f6-6dec-45bb-8941-a9451fd03b73.png" height="300">
<img src="https://user-images.githubusercontent.com/111907274/229563657-35d64d49-e1f7-4a0c-a0f7-b80f9aa52d33.png" height="300"

## Version 2 
Version 2 is where there was some real success. It used the frame from last version, but upgraded all the electronics
- **Hardware**

    All Traxxas hardware was removed, and a MAKERX GO-FOC HI100 vesc was using in combination with a Flipsky 7070 100Kv motor. Aluminum flashing was used to make sidewalls for the battery bay. The Arduino was also removed.
 
- **Construction**

This was a 16s system so the wiring harness was converted from 8s2p to 16s1p. The previous mount plate for the drive assemble was removed. A new motor mount was made, the motor now had enough torque to attach the sprocket directly to the motor. The Vesc had an ADC directly on it, so the arduino wasn't necessary for converting to PPM or PWM. A charging port was also added, along with a 16s battery balancer to keep a Lipo cell from over-draining or exploding.

<img src="https://user-images.githubusercontent.com/111907274/229567436-efd1c1d7-e327-4b2f-affa-04c9bcde456f.png" height="300">
<img src="https://user-images.githubusercontent.com/111907274/229568426-d1ef6074-2411-441d-9db5-c495b497b06b.png" height="300">

- **Results**
This version was amazing. It could sustain about 38mph, with a 21/80 sprocket ratio. See video link below. The biggest issue was charging, and waterproofing. I had to disassemble the scooter an annoying amount to charge it. Any day, there was even a heavy dew I couldn't use it. After a couple of months of use the quickly made parts started to ware and become unreliable. This is what led to version 3.



## Version 3 
- **Hardware**
- **Construction**
- **Results**