## The structure of the Planet class

In order to get an easy access to the planets properties, we decided to make a Planet class:

```csharp
using UnityEngine;

public class Planet
{
    public GameObject gObject;
    public float Velocity; // Orbial velocity in km/s 
    public float EqVelocity; // Equatorial velocity in km/s 
    public float Inclination; // Orbital inclatnation to the suns equator in degrees
    public float Tilt; // Axial tilt to orbit in degrees 
    public float mass;

    /// <sumary>
    /// Creates a planet
    /// </sumary>
    /// <param name="gameObject">The Unity Game Object</param>
    /// <param name="velocity">Orbial velocity in km/s </param>
    /// <param name="eqVelocity">Equatorial velocity in km/s </param>
    /// <param name="tilt">Axial tilt to orbit in degrees </param>
    /// <param name="inclination">Orbital inclatnation to the suns equator in degrees</param>
    public Planet(GameObject gameObject, float velocity, float eqVelocity, float tilt, float inclination)
    {
        gObject = gameObject;
        Inclination = inclination;

        Velocity = velocity;

        Tilt = tilt;
        mass = gObject.GetComponent<Rigidbody>().mass;
    }

    public Vector3 getPosition()
    {
        return gObject.transform.position;
    }
}
```

By doing so we now have the data of a planet structured, which can be accessed through the planet class fields. These include:
- gObject (Reference to the GameObject of the planet) 
- Velocity (Reference to the orbital velocity of the planet)
- EqVelocity (Reference to the Equatiorial rotation velocity)
- Inclination (Reference to the Orbital inclination to the sun equator)
- Tilt (Reference to the Axial tilt)
- mass (Reference to the mass of the planet)

## Applying gravitational force

### Step 1 - What is gravitational force?
Gravitational force is the force which makes bodys with mass attract to each other. In order to apply and simulate this attraction among the planets, one can use "Newton's theory of gravition: $F=G \frac{m_1 \cdot m_2}{r^2}$.

### Step 2 - How we apply the gravitational force
The sun has the greatest gravitational force on all the planets, but the other planets still affects each other by applying their own gravitational force. This made us decide on using one script to affect a planet gravitational force by adding all of the other planets. This can be seen below, where a foreach loop in a for each loop is used to apply all of the planets (except oneself) gravitational force on each planet:
  
```csharp
foreach (Planet p1 in planets)
        {
            foreach (Planet p2 in planets)
            {
                if (!p1.Equals(p2))
                {
                    float r = Vector3.Distance(p1.getPosition(), p2.getPosition());

                    p1.gObject.GetComponent<Rigidbody>().AddForce((p2.getPosition() - p1.getPosition()).normalized * (G * (p1.mass * p2.mass) / (r * r)));
                }
            }
        }
```
This result in all of the planets accelerating towards the sun.

### Setting the initial velocity to get a orbit.

In order to not have a 