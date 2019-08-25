**Random spawn objects** are objects that spawn in real time, meaning their state is not read from a file and is not saved too. Inspector sets the **density** and and **radius** (also called distance) at which objects are spawned.

## Spawning algorithm

We consider player's position across 2 frames:
* A - player's position at frame 1
* B - player's position at frame 2
* r - spawn object visibility **radius** - set by inspector

![](https://i.postimg.cc/tTGrJb1P/image.png)

A2 is the area visible in the 2nd frame but not in the first frame. The probability of spawning a rock in this area is then:

![](https://latex.codecogs.com/png.latex?%5Cbg_white%20%5Cfrac%20%7BA_2%7D%7Bdensity%7D)

To calculate A2 we will subtract the common area from the area of the circle. To calculate the common area we subtract the green triangle area from the sector with angle ɑ.

To find ɑ we will use law of sines:

![](https://latex.codecogs.com/png.latex?%5Cbg_white%20%5Cfrac%20%7Ba%7D%7Bsin%20%5Cfrac%20%7B%5Calpha%7D%7B2%7D%7D%20%3D%20%5Cfrac%20%7B%5Cfrac%20%7B1%7D%7B2%7Dd%7D%7Bsin%20%5Cbeta%7D)

and  Pythagoras' theroem:

![](https://latex.codecogs.com/png.latex?%5Cbg_white%20a%20%3D%20%5Csqrt%7Br%5E2%20-%20%5Cfrac%7B1%7D%7B4%7Dd%5E2%7D)

which gives us:

![](https://latex.codecogs.com/png.latex?%5Cbg_white%20sin%20%5Cfrac%7B%5Calpha%7D%7B2%7D%20%3D%20%5Csqrt%20%7B1%20-%20%5Cfrac%20%7Bd%5E2%7D%7B4r%5E2%7D%7D)

Now we can calculate common area:

![](https://latex.codecogs.com/png.latex?%5Cbg_white%202%20%5Ccdot%20%28%5Cfrac%7B%5Calpha%7D%7B2%5Cpi%7D%5Cpi%20r%5E2%20-%20%5Cfrac%7B1%7D%7B2%7Dr%5E2sin%20%5Calpha%29%20%3D%20r%5E2%20%28%5Calpha%20-%20sin%20%5Calpha%29)

And finally:

![](https://latex.codecogs.com/png.latex?%5Cbg_white%20A_2%20%3D%20%5Cpi%20r%5E2%20-%20r%5E2%28%5Calpha%20-%20sin%5Calpha%29%20%3D%20r%5E2%28%5Cpi%20-%5Calpha%20&plus;%20sin%5Calpha%29)