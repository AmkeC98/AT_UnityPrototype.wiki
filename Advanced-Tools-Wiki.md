# Introduction / Justification
## More and more developers are using Godot Engine
In recent years, the Godot Engine has experienced a significant rise in popularity, particularly among indie developers, educators, and open source enthusiasts seeking more control and transparency in their tools. This became more clear in 2023 after Unity announced a controversial runtime fee.
- Godot doubled its user base in just one month following Unity’s fee announcement — growth it usually saw over an entire year (Game World Observer, 2024).
- In the GMTK Game Jam 2024, Unity’s usage dropped from 59% to 43%, while Godot’s share jumped from 19% to 37%, making it the second most used engine in the jam (App2Top, 2024).

## FPS testing in 2D collision detection is relevant
Collision detection is one of the most important performance challenges in 2D games. Especially when these games can contain hundreds or thousands of interacting objects. Genres like platformers, roguelikes, and arcade-like games often rely on fast physics systems. Differences in how engines handle physics can have a big impact on the framerate (fps) and responsiveness.

In this project I will test and compare:
- Different collider types (circles, box, etc.)
- Number of objects (100, 500, 1000, etc.)
- Object movement types (static, falling, bouncing, etc.)
The project will offer a benchmark of engine performance for 2D games in Unity and Godot.


# Evaluation Proposal
Compare the FPS during collision detection in various 2D scenarios in both Unity and Godot with different workloads. For example, different collider types, number of objects, type of objects, rigid body settings, etc.


# Methodology
To evaluate how collision detection affects performance in Unity and Godot, I created a simple 2D prototype in each engine. The goal was to measure Frames Per Second (FPS) under different collision scenarios using basic shapes and physics body types. The test scenes were based on tutorials provided by each engine’s documentation.
## Test Setup
Each engine used a flat 2D scene with a basic camera and no added background visuals. I created prefabs in Unity and scenes in Godot with either a BoxCollider2D or CircleCollider2D shape attached to a physics body.
- StaticBody2D or Static Rigidbody2D for non-moving objects.
- Rigidbody2D for falling or bouncing objects.
All objects were coded into the scene using a loop at the start of the game. Object positions were generated in a grid layout. For the random placement I used a fixed random seed to keep results consistent between tests.

## Variables tested
Collider type:
- BoxCollider2D
- CircleCollider2D
Body type:
- Static (non-moving)
- Rigidbody2D (falling and bouncing)
Object count:
- 100 objects
- 500 objects
- 1000 objects
- 5000 objects
- 10000 objects
Movement:
- Static objects
- Objects falling due to gravity or moving with a set velocity
- Objects bouncing

## FPS Measurement
I used built-in FPS methods in both engines.
- Unity: 1.0f / Time.deltaTime
- Godot: Engine.get_frames_per_second()
Each scenario was measured for 10 seconds. The FPS readings were averaged over this period to reduce fluctuation. 

## Test Scenarios
1 | Static boxes | BoxCollider2D | Static | No movement | 100 / 500 / 1000 / 5000 / 10000

2 | Static circles | CircleCollider2D | Static | No movement  | 100 / 500 / 1000 / 5000 / 10000

3 | Falling boxes | BoxCollider2D | Rigidbody2D | Yes movement  (gravity) | 100 / 500 / 1000 / 5000 / 10000

4 | Falling circles | CircleCollider2D | Rigidbody2D | Yes movement  (gravity) | 100 / 500 / 1000 / 5000 / 10000

5 | Bouncing boxes | BoxCollider2D | Rigidbody2D | Yes movement  (bouncing) | 100 / 500 / 1000 / 5000 / 10000

6 | Bouncing circles | CircleCollider2D | Rigidbody2D | Yes movement  (bouncing) | 100 / 500 / 1000 / 5000 / 10000


# Results
[AT_Test_Results.xlsx](https://github.com/user-attachments/files/20970329/AT_Test_Results.xlsx)

![UnityChart](https://github.com/user-attachments/assets/cb26bd88-c5c2-4b83-ac24-e42eb492cf3f)

![GodotChart](https://github.com/user-attachments/assets/a84cdf17-1971-48f5-8117-6c22650ab7e4)

![TotalChart](https://github.com/user-attachments/assets/5c67e985-4df5-44b6-a38e-c44992c71d16)


# Evaluation
1. Unity maintains high FPS across (almost) all scenarios)
- Unity consistently achieves FPS well above 300, even with 1000 objects.
- Slight dips are visible as object count increases, but performance remains smooth.
- Rectangle colliders perform slightly better than circle colliders at higher object counts.
2. Godot caps around 60 FPS
- It may have a vsync cap or internal framerate limiter enabled by default.
- When object count rises above 1000, Godot's FPS dips, suggesting stable but capped performance.
3. FPS is not linear to object count
- Unity shows minor performance degradation as objects increase (especially from 500 to 1000).
- Godot’s FPS remains almost flat, which can mask the real cost of physics calculations if not uncapped.


# Conclusion
- Unity outperforms Godot in raw FPS under identical 2D collision scenarios, especially with higher object counts.
- Godot maintains consistent but capped FPS, likely due to built-in settings such as vsync or framerate limiting.
- This indicates that Unity may be better suited for 2D games with high collision workloads if raw performance is a key factor.
- Godot, while stable, may require advanced configuration to uncap framerate and more accurately reflect its physics engine’s raw performance.


# References
- Godot doubled its user base in month after Unity rolled out its controversial pricing update | Game World Observer. (2024, 27 maart). Game World Observer. https://gameworldobserver.com/2024/03/27/godot-doubled-user-base-after-unity-controversy
- Organizers of the GMTK Game Jam: Over the year, the share of Unity games declined sharply, while the share of Godot games increased. (2024, 23 augustus). app2top.com. https://app2top.com/news/organizers-of-the-gmtk-game-jam-over-the-year-the-share-of-unity-games-declined-sharply-while-the-share-of-godot-games-increased-270588.html


