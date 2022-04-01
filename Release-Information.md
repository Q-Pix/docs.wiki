## Current Release:
The current QPix release is **QPix v1.0.0**. This release includes
- qpixg4 v1.0.0
- qpixrtd v1.0.0
- qpixar v0.2.0


## Previous Releases:
**QPix v0.2.0** -- Q_PIX_GEANT4 v0.1, Q_PIX_RTD v0.1.2, qpixar v0.2

**QPix v0.1.0**  -- Q_PIX_GEANT4 v0.1, Q_PIX_RTD v0.1.1, qpixar v0.1



## How it works
<img src="https://user-images.githubusercontent.com/50931637/160149179-f4cfdb8a-fc1d-4d6b-aa7f-67a53f3acf4c.jpeg" width="1000">

### Q_PIX_GEANT4

This package takes in a set of Geant4 parameters, usually in a file, and outputs a .root file of all deposits in the event. Each deposit will have a x_i, x_f, y_i, y_f, z_i, z_f, t_i, and t_f. All parameters are needed to reconstruct the full dE/dx physics of the event.

For more information, visit [https://github.com/Q-Pix/Q_PIX_GEANT4/wiki](https://github.com/Q-Pix/Q_PIX_GEANT4/wiki).

### Q_PIX_RTD

This package will take in the .root file produced in Q_PIX_GEANT4, and a set of parameters. It will then convert each ionization energy deposit (in MeV) into individual electrons, and simulate the diffusion and drift toward the pixel wall according to the parameters. It will output a .root file of each reset, along with other properties of the reset.

For more information, visit [https://github.com/Q-Pix/Q_PIX_RTD/wiki](https://github.com/Q-Pix/Q_PIX_RTD/wiki).

### qpixar

This package takes in the .root file produced by Q_PIX_RTD and uses uproot to open the file, pull out the desired properties of each reset and then output the desired properties as a file in the format of your choosing. 

For more information, visit [https://github.com/Q-Pix/qpixar/wiki](https://github.com/Q-Pix/qpixar/wiki).