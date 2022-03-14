# The first entry - Or what are we even doing?

## Scale of the Universe

You might be aware space is vast and empyty and that we, on a pale blue dot
orbiting a giant ball of gas and flames are relativley insignificant. This is at
least one of the observations we made when we first started simulating the solar
system.

In practice this menas that when we try simulate the solar system theres a lot of
empty space to simulate with the intresting parts of the simulation begin few and
far between.

## Step 1 - Gather data

The first step in simulating something is to understand what you're going to simulate.
To do this we went on Wikipedia and looked at the orbital and physical
charactheristics of the different planets and sumarized them in a spreadsheet.
The charactheristics we identified as important were:

- Diameter of the planet (in 1000 km)
- Mass (in 10<sup>23</sup> kg)
- Distance to the Sun (in 1000 km)
- Orbital velocity (in km/s)
- Equatorial velocity (in km/s)
- Axial tilt (in ° to orbit)
- Orbital inclanation (in ° to the Sun's equator)

Charchteristics we omitted were:

- Eccentricity
- Flattening
- Satellites

As you may or may not know the planets in the solar system does not orbit around
the Sun in a perfect circle but their orbits are elepitic. In our simulation we
choose to assume their orbits are perfect circles to start with and if time allows
it we might revise this.

We also choose to assume all the celestial bodies are perfeclty round since they
are pretty round and their roundness wont affect the forces in the simulation.

In the interest of time we also choose to not include any moons or other satelites
around the planets to start with since they don't play a major role in the force
of gravity on the plaets.

## Step 2 - Create the simulation

The second step is to create the objects that are going to be simulated, and it
looked like figure 2.1 once textures were added.

![Scale of the solar system](https://user-images.githubusercontent.com/52171526/158207070-ceaf372e-33ce-4fe1-9cdd-0b78804cce9d.png)
Fig 2.1: The solar system with one solar radius between each planet.

As you can (not) see the inner planets are barely visible at the current zoom level.
However, the distance between the planets is one solar radius (695,700 km), in
reality Mercury should be 20 times further from the Sun in order to be accurate and
Neptune should be over an aditional 1600 solar radiuses further out.

While it would be a more accurate simulation to have the planets be so far away it
would be tremendously boring to watch (you would have to wait for a 165 years for
Neptune to complete one orbit). So, in order to create something as interesting as
the Pitch Drop experiment we decided to keep

A problem that came up during the creation of the inital version was the following:

![image](https://user-images.githubusercontent.com/52171526/155838610-3d616323-35ec-4854-85f9-600471e77cf7.png)
![image](https://user-images.githubusercontent.com/52171526/158204234-30598cbb-31c2-4924-b394-40bd85e1b12a.png)

