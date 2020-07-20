# Frequency modulation

## Why is the frequency of the photometric variation modulated?

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/04_freq.png" width=600px>

Consider the prograde rotation of an aligned planet with a static surface distribution (left). The spin rotation frequency is defined by fspin = 1/(the sidereal day of the planet). [The sidereal day](https://en.wikipedia.org/wiki/Sidereal_time) is the period required for the planet to make one rotation about the inertial reference frame of the stellar system. The period of the photometric variation is identical to the so-called [synodic day](https://en.wikipedia.org/wiki/Synodic_day), which is defined as the period that it takes to rotate once around the central star. The apparent diurnal periodicity derived from the photometric variability is then fobs = fspin−forb, where forb = 1/(the orbital period) is the orbital frequency. For the retrograde rotation (right panel the obliquity of 180 degree), we obtain fobs = fspin + forb. We are then faced with the question of how the obliquity changes the apparent diurnal periodicity (middle).

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/02_fm.PNG" width=400px>

The above figure shows the case of the obliquity = 90 degree (pole-on). The rotation axis of the illuminated area is not aligned with the spin axis. The illuminated area painted in white moves in the direction of the red arrow.  The representative point (the weighted center) of the illuminated area is indicated by a filled cross. When the latitude of the weighted center moves from the center (I) to the left (II), the apparent rotation speeds up. The shift of the weighted center to the right decelerates the apparent rotation (III). Thus, the motion of the illuminated area modulates the frequency of the apparent rotation.

_Explanation based on Section 2 in [Kawahara 2016](https://arxiv.org/abs/1603.02898)_

Note that this method was recently tested by using a global circulation model (GCM) for various obliquities ([Nakagawa+2020](https://arxiv.org/abs/2006.11437))

## Modulation factor

We define the modulation factor as a function of the orbital phase (Theta). 

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/00_freq.png" width=250px>

The modulation factor depends on the obliquity. The maximum weighted longitude approximation assumes that variability can be mainly attributed to the surface at the maximum weighted longitude. The explicit form of the modulation factor can be computed by the phase shift of the maximum weighted longitude. in [sot](https://github.com/HajimeKawahara) package, [fm/rottheory.py](https://github.com/HajimeKawahara/sot/tree/master/fm) provides this factor.  

<img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/rott.png" Titie="Fig 2 in Kawahara 2016" Width=220px><img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/rott2.png" Titie="Fig 2 in Kawahara 2016" Width=220px><img src="https://github.com/HajimeKawahara/sot/blob/master/data/fig/rott3.png" Titie="Fig 2 in Kawahara 2016" Width=220px>

The modulation factor on the maximum weighted longitude approximation, computed by rottheory.py.