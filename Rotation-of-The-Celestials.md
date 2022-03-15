# Orbital Inclination to Sun equator

## Step 1 - Orbital inclination?

Since we have up til this point spawned every planet on the same y-value, their orbital trajectory has been parallel to each other. This is not the case in real life where their orbit inclination differ "looking" from the sun equator. In order to implement this we can either decide to rotate the velocity vector or we can move the the planets. The latter was chosen since it's a lot easier, since only pythagoras is needed to calculate how much higher the planets have to move along the y-axis.


## Step 2 - Implementation of The Orbital Inclination
In order to get every planet to have the correct orbital Inclination we simply have a foreach loop that gets the planets x value (distance from the sun) and later calculates what the y value should be with: 
tan(Inclination) = Sin(Inclination)/Cos(Inclination) => tan(Inclination) = y/x => y = tan(Inclination) * x. 

```csharp
foreach(Planet p in planets){
            if (!p.gObject.name.Equals("Sun")){
                p.gObject.GetComponent<TrailRenderer>().enabled=false;
                p.gObject.transform.position = new Vector3(p.getPosition().x,
                    Mathf.Tan((p.Inclination / 360.0f) * 2.0f * (float)Math.PI) * Vector3.Distance(p.getPosition(), planets[0].getPosition()),0);

                p.gObject.GetComponent<TrailRenderer>().enabled=true;
            }
        }
```

# The Axial Tilt
## Step 1 - Axial what?
The axial tilt is the tilt from the perpendicular vector upward of the orbit for each planet. 

## Step 2 - Implementation of the quite complicated Axial Tilt
In order to replicate the axial tilt we realized the the velocity vector is perpendicular to the sun, further (since we haven't moved the planets yet) we can attain a perpendicualar vector to the velocity by getting a vector from the planet towards the sun. By doing all of this, we can now take the cross product of these vectors the get a vector pointing upward from the orbit. Since we further want the vector to have it's Y axis pointing upward we rotate the vector along it's x Axis by 90 degrees. Lastly subtracting the tilt to get the given result. This is done with the code below:
```csharp
foreach (Planet p in planets)
        {
            Vector3 v_direction = p.gObject.GetComponent<Rigidbody>().velocity.normalized;
            Vector3 v_directionSun = (planets[0].getPosition() - p.getPosition()).normalized;
            Vector3 crossV = Vector3.Cross(v_directionSun,v_direction);
            crossV = Quaternion.AngleAxis(90 + p.Tilt, Vector3.left) * crossV;
            p.gObject.transform.rotation = Quaternion.LookRotation(crossV);

        }
```
## Step 3 - Equatorial Rotation
With above steps done and the planets having the right tilt, we simply need to rotate the y-axis which is now acting as the rotational axis. The speed is determined by the EqVelocity. 

```csharp
foreach (Planet p in planets){
            p.gObject.transform.Rotate(0, p.EqVelocity, 0, Space.Self);
        }
```