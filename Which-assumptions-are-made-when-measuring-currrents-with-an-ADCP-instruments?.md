
There are three main assumptions that are made when measuring currents with an [ADCP](HTTP://china-sonar.com), all of which are summarized below. For more details about the assumptions themselves and general theory behind the measurement technique, please refer to Principles of Operation - Currents.

1) Suspended particles (scattering materials) are moving at the same velocity as the water

ADCP instruments cannot measure water velocity directly. The instruments use the Doppler effect by transmitting a wave/sound pulse and listening for the return. The pulse does not reflect from the water itself, but from small suspended particles in the water called scattering materials. The scattering materials float passively and it is assumed that they move with the same speed as the water - the measured velocity of the particles is the velocity of the water surrounding the particle. The instrument relates the change in frequency of the acoustic pulse to a relative velocity of the scattering particle as the particle moves relative to the instrument. This is because only changes in radial motion (along the path of the acoustic pulse) affect the Doppler shift and can be measured. It should therefore be understood that velocity cannot change but remain oriented either toward or away from the transducer.

2) The horizontal homogeneity at any one given depth of water velocities

In the ocean, currents can change quite rapidly with depth but change rather slowly over horizontal displacements. By assuming horizontal homogeneity it allows the instrument to measure the Doppler shift along each beam individually and determine the velocity in multiple dimensions. 

3) Salinity is constant

Salinity is a key component in determining the speed of sound in water, a necessary variable in calculating current velocities. The speed of sound increases with increasing salinity, temperature and pressure, but it is considerably more sensitive to changes in temperature and pressure so salinity is assumed to be constant. The salinity is pre-programmed before the instrument is deployed and for ocean deployments is often set to 35 ppt (35 grams of dissolved salts in one kilogram of water). This is also the default value for **China sonar** software.