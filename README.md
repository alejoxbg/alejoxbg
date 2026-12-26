<div align="center">

# Alejandro Naranjo

## Robots, Maps and a Machine That Sells Nuts

<a href="https://alejoxbg.github.io/"><picture><source media="(max-width: 767px)" srcset="img/strip-phone.webp"><img src="img/strip.webp" alt="Six photos: a robot with rubber tracks on dead leaves, a delivery robot, a vending machine, a green circuit board, Alejandro sitting between samurai armors, and a torii in the sea"></picture></a>

*(The robot I built at university, the one I work on, the machine I made, its circuit board, me, and Miyajima)*

</div>

---

### **TL;DR**

**IT Platform & Security Engineer @ Robot.com** (formerly Kiwibot) · **Co-founder & CTO @ Nutstore** · Mechatronics engineer · Based in Medellín, Colombia 🇨🇴 · Soon in Japan 🇯🇵

I've spent five years with delivery robots. First I rescued them, then I built the maps they follow, and now I run the cloud and the security behind them.

🥜 **Plot twist:** on my own time I also made a vending machine that sells nuts. All of it: the circuit board, the firmware, the screens, the payments and the cloud.

* 🤖 **Core stack:** Python, TypeScript & React, ROS 2, OSRM, FastAPI, PostgreSQL, Docker, Google Cloud
* 🚀 **Scale:** 500+ robots in 39 locations, and 10,000 routes planned every day
* 🧭 **Domains:** maps & routing · robotics · vision models · cloud platforms · security · hardware
* 📜 **Patent:** co-inventor of [US 12,761,046 B2](https://patents.google.com/patent/US12761046B2/en), granted in October 2026
* 🏙️ **Rather play than read?** [My website](https://alejoxbg.github.io/) is a small city. Close a sidewalk and watch the robots find another way
* 📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/alejandro-naranjo-z) · [Website](https://alejoxbg.github.io/) · [En español](https://alejoxbg.github.io/es/)

> The full story, and the human behind it, is below 👇

---

### **Who Am I?**

Hi there! 👋 I'm Alejandro, and this is me in a strategy meeting at Kokura Castle. I'm the one without armor.

<img src="img/kokura.webp" width="34%" align="right" alt="Alejandro sits cross-legged at the head of a room in Kokura Castle, between figures of samurai in armor">

* 🎻 I play the violin. In Japan I visited the school that inspired *K-On!*: there's a room full of guitars, and a table set for tea.

* 🈁 I'm learning Japanese. Every time I unlock my phone, it asks me for a kanji, because I made an app that does exactly that.

* 🎴 I like karuta, a game where you have to recognize an old poem before the other player does. I made an app for that one too. There's a pattern here.

* 🎥 In 2021 I recorded a four-minute video to explain [what ROS is](https://www.youtube.com/watch?v=LMc2XPho2tM), in Spanish. It has more than 3,000 views.

* 🐿️ I drew a circuit board, and I put a squirrel on it.

<br clear="all">

In 2026 I spent three weeks in Japan. I presented a paper in Kitakyushu, and then kept going all the way to Tokyo. I came back with 500 photos. [The good ones are here](https://www.instagram.com/alejandro_naranjo_z/), and these are four of them:

<div align="center">

<a href="https://www.instagram.com/alejandro_naranjo_z/"><picture><source media="(max-width: 767px)" srcset="img/japan-phone.webp"><img src="img/japan.webp" alt="Four photos of Japan: a red torii in the sea, a school table set for tea, a path under red torii, and a summer festival with paper lanterns"></picture></a>

*Miyajima, the K-On! school, Fushimi Inari and a summer festival*

</div>

---

### **What Am I Doing?**

By day I'm an **IT Platform & Security Engineer at Robot.com**. The services that tell the robots where to go live in the cloud, and I keep them running and safe.

The rest of the time I'm the **CTO of Nutstore**, which means that if the machine stops selling nuts, it's my problem.

#### **What Are My Skills?**

I've been four kinds of engineer, sometimes in the same week:

<details>
<summary><b>🗺️ The Mapmaker</b></summary>

* 🧭 **Routing:** OSRM and Lua, with a cost for the risk, the signal and the time of each stretch
* 🌍 **Maps:** OpenStreetMap extended with sidewalks, ramps and crossings, and version control for every change
* 🖥️ **Editors:** web tools to draw and review maps, in React and TypeScript
* 🤖 **Robots:** ROS and ROS 2, Nav2, RTK GPS, Gazebo and Webots

</details>

<details>
<summary><b>🧠 The AI Engineer</b></summary>

* 👁️ **Vision models in production:** Gemini on Vertex AI, always with a person who confirms
* 🏋️ **Training:** PyTorch, Hugging Face, OmniVLA and LeRobot, for models that drive from what the camera sees
* 🏷️ **Data:** automatic labels for the images that train the models
* 🧑‍💻 **Every day:** Claude Code is part of how I write software

</details>

<details>
<summary><b>☁️ The Platform Engineer</b></summary>

* 🏗️ **Google Cloud:** Cloud Run, Cloud Build, Cloud SQL, BigQuery, Pub/Sub, IAM
* 🚢 **Releases:** Docker, GitHub Actions, three environments, and tests before anything reaches a robot
* 🔐 **Security:** least privilege, alerts for strange access, and the response when one goes off
* 📨 **Data on the move:** Kafka, PostgreSQL, FastAPI

</details>

<details>
<summary><b>🔧 The Maker</b></summary>

* ⚡ **Electronics:** circuit boards of my own, Teensy, servo motors, Modbus
* 🔩 **Firmware:** C++
* 📲 **Screens:** Flutter for the machine, Kotlin for my phone
* 💳 **Payments:** card and QR, both certified by Colombian payment networks

</details>

---

### **What Have I Done?**

*Each chapter opens with a short summary. Expand it for the full story.*

#### Kiwibot → Robot.com (2021 - Present)

Five years, three jobs, one kind of robot. This is who I work for, and what it sees on its way to deliver somebody's lunch:

<table>
  <tr>
    <td width="29%" align="center">
      <a href="https://www.robot.com"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/kiwibot-still.webp"><img src="img/kiwibot.webp" width="197" alt="A Kiwibot delivery robot blinks with its two round eyes"></picture></a>
    </td>
    <td width="71%">
      <a href="https://github.com/JohnBetaCode"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/autonomy-still.webp"><img src="img/autonomy.webp" width="600" alt="What the robot sees while it drives: the map from above, its position, the path ahead and its three cameras"></picture></a>
    </td>
  </tr>
  <tr>
    <td align="center">The robot</td>
    <td align="center">Its map, its position, the path ahead and its cameras</td>
  </tr>
</table>

*Pictures by the team, first shared by [Beta](https://github.com/JohnBetaCode), who led it.*

<details>
<summary><b>📖 The full story: from the service desk to a patent</b></summary>

<br>

**🆘 The rescue (2021 - 2022).** I joined at the service desk. When a robot got stuck on a sidewalk, I was the first to respond. Failures were found late and by hand, so I wrote bots that spot them and tell the person who can fix them. Fixing one went down to a third of the time.

**🗺️ The map (2022 - 2026).** Maps for cars don't know about curbs, ramps or a crossing with no traffic light. In 2022 I wrote the first line of a map editor made for sidewalks. Then came version control, so that a person reviews every change before a robot sees it. Then a service that plans each trip and weighs its risk, its signal and its time. And then vision models that look at a blocked path and ask somebody on Slack before they close it for the whole fleet.

**📜 The patent.** Seventeen months after that first line, we filed it. It was granted in October 2026.

**☁️ The cloud (since November 2026).** Now I look after the platform under all of that, and its security.

<div align="center">

<img src="img/team.webp" width="620" alt="The twelve people of the AI and robotics team at Kiwibot">

*The AI & robotics team, when we were still called Kiwibot*

</div>

</details>

<details>
<summary><b>🏆 What changed along the way</b></summary>

<br>

* 🚧 When a robot finds a closed sidewalk, the others avoid it in **1 minute**. It used to take a day.
* 📦 Every order is delivered in **30% less time** than with public maps.
* ✏️ Keeping the maps up to date takes **90% less work**.
* 🔧 Robots that fail get fixed in **a third of the time**.

Want to see how each one works inside? [My website opens them up](https://alejoxbg.github.io/#work).

</details>

#### Nutstore (2023 - Present)

A vending machine where you mix your own nuts. I co-founded the company and made the whole product, and it sells every weekday at Universidad de los Andes, in Bogotá.

<div align="center">

<a href="https://nutstore.com.co"><picture><source media="(max-width: 767px)" srcset="img/nutstore-phone.webp"><img src="img/nutstore.webp" alt="The orange Nutstore machine, the menu on its touch screen with nuts and prices, the last step with the bag on the nozzle, and a green circuit board with a squirrel"></picture></a>

*The machine, two of its screens, and the squirrel*

</div>

<details>
<summary><b>📖 The full story: a year from the first line to the first card</b></summary>

<br>

You mix up to 12 portions on a touch screen, pay by card or QR, take a paper bag and fill it yourself. Behind that there's a circuit board I drew, firmware that moves six motors, a computer that follows each sale from start to end, and a cloud that costs US$10 a month.

Half a turn of a wheel is one portion. If a nut gets stuck, the motor lets go, turns the other way and tries again, up to three times.

Twelve months after the first line of code, card payments were certified. Later I rewrote the whole platform in seven weeks and put it back in production. The big screen also earns its place: it plays about 1,400 ads a day.

[Visit Nutstore](https://nutstore.com.co) or [take the machine apart](https://alejoxbg.github.io/#nutstore) on my website.

</details>

#### Apps I Needed, So I Made Them

Two Android apps, in Kotlin. **Kanji Unlock** asks me for a kanji each time I unlock my phone, and brings back the ones I forget. **Karuta** sings the 100 poems, plays against me, and times my hand from the syllable that decides.

<div align="center">

<a href="https://alejoxbg.github.io/#apps"><picture><source media="(max-width: 767px)" srcset="img/apps-phone.webp"><img src="img/apps.webp" alt="Four screens: how is this kanji read, draw the kanji for “see”, a match of karuta against the app, and a photo of 47 cards with their names"></picture></a>

*Read it, draw it, be faster than the app, or take a photo and it names every card*

</div>

#### University: a Robot for Coffee Farms (2016 - 2021)

Mechatronics engineer from Universidad Autónoma de Occidente, in Cali, with an Academic Excellence Award. My robot was [Capulus](https://github.com/alejoxbg/Capulus): rubber tracks, 3D printed wheels, a stereo camera and an NVIDIA Jetson, made to work between coffee plants. When it was ready I took it outside and filmed it on everything I could find.

<div align="center">

<a href="https://www.youtube.com/@alejandronaranjozapata4541"><picture><source media="(max-width: 767px)" srcset="img/capulus-phone.webp"><img src="img/capulus.webp" alt="Eight videos of Capulus: on clay, sand, loose soil, dead leaves, stones, a steep slope and a ramp, and the map it makes"></picture></a>

▶️ [Clay](https://www.youtube.com/watch?v=wxTj9PQYA7k) · [Sand](https://www.youtube.com/watch?v=li9W9HmYzyw) · [Loose soil](https://www.youtube.com/watch?v=HojnNlN5cx4) · [Dead leaves](https://www.youtube.com/watch?v=u7Mu3nHOWaU) · [Stones](https://www.youtube.com/watch?v=qKAStCBspZ8) · [A 45° slope](https://www.youtube.com/watch?v=qe7ARUNCyiY) · [A 30° ramp](https://www.youtube.com/watch?v=1zGozAyOAkI) · [The map it made](https://www.youtube.com/watch?v=74ZAOpA_L4A)

</div>

<details>
<summary><b>📖 More from those years, and after</b></summary>

<br>

* 🛞 **[Pompeyo](https://github.com/alejoxbg/pompeyo)**, a six-wheeled rescue robot that lived in a simulator ([video](https://www.youtube.com/watch?v=tc8YXEO9Caw))
* 🚗 **[Object detection with KITTI](https://github.com/alejoxbg/Object-Detection-KITTI)**, YOLO trained to find cars, people and cyclists ([video](https://youtu.be/U03oHCGa-6I))
* 🎓 **Data Science for All, with honors**, a 375-hour program by Correlation One and Colombia's ICT ministry (2022)
* 🎓 **Master's in AI and Big Data**, Universidad Católica San Antonio de Murcia, Spain (2024 - 2025)

</details>

---

### **Publications, Talks & Teaching**

* 📄 **First author**, *Field Lessons on Conditional Participation*: what six years of robots on sidewalks taught us about people. [DCP-HRI workshop](https://sites.google.com/view/dcp-hri/the-1st-workshop), **IEEE RO-MAN 2026** (Kitakyushu, Japan)
* 🎤 **Speaker**, *AI and robotics as a service*, at a congress with [more than 4,000 attendees](https://www.lanacion.com.co/1er-congreso-internacional-de-robotica-de-corhuila-reunio-a-expertos-de-talla-mundial/). **CORHUILA 2024** (Neiva, Colombia)
* 🏅 **Merit recognition** for Capulus at **RedCOLSI 2021**, the national meeting of student researchers ([my talk](https://www.youtube.com/watch?v=kL_DhmG8Bpo), in Spanish)
* 🎥 **Teaching, in Spanish:** [What is ROS?](https://www.youtube.com/watch?v=LMc2XPho2tM) in four minutes, and [how to install ROS 2](https://www.youtube.com/watch?v=7QP8f9jnSnc) and run your first simulations

<details>
<summary><b>📸 The workshop in Kitakyushu</b></summary>

<br>

<img src="img/workshop.webp" alt="The people of the DCP-HRI workshop at IEEE RO-MAN 2026, in Kitakyushu, Japan">

</details>

---

### **Patent**

* **[US 12,761,046 B2](https://patents.google.com/patent/US12761046B2/en)**, *System and Method for Mapping and Routing for Robotic Last-Mile Delivery Infrastructure*. Granted on October 13, 2026.

In plain words: the robots drive a city, write down every corner, ramp and obstacle, and give each way a score for its signal, its risk and its time. I'm one of the four inventors, with Andrés Chavez, John Betancourt (yes, Beta) and Pedro Gonzalez.

---

### **Let's Talk**

Maps, robots, vending machines, kanji, violins. Any of them is a good excuse.

* [LinkedIn](https://www.linkedin.com/in/alejandro-naranjo-z) 👔
* [Website](https://alejoxbg.github.io/) 🏙️
