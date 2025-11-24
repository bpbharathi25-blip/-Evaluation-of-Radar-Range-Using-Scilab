## Evaluation of Radar Range Using Scilab
## Aim
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.

## Theory
The Radar Range Equation is a key relationship used in radar system design to determine the maximum distance (range) at which a radar can detect a target.

It is expressed as:
<img width="1035" height="354" alt="image" src="https://github.com/user-attachments/assets/d2044775-f5bd-4132-b5a3-d491bd41ffdf" />

## Algorithm
1. Initialize constants:

      λ (wavelength) = 0.03 m
      σ (radar cross section) = 1 m²
2. Vary each parameter while keeping the others constant:

   Pt: 0.1 → 10
   Gt: 1 → 50
   Pm: 1e⁻¹⁵ → 1e⁻¹⁰

3. Compute maximum range using: R_max = ((Pt * Gt² * λ² * σ) / ((4π)³ * Pm))¼

4. Plot the following:

Pt vs Rmax
Gt vs Rmax
Pm vs Rmax

## Procedure
1. Refer to the Algorithm and write the Scilab code for the experiment.
2. Open Scilab on your system.
3. Create a New Editor File:
    ->Go to File → New → Script.
4.Type Your Code in the editor window.
5.Save the File with a suitable name (e.g., radar_range.sce).
6.Execute the Code:
   -> Press F5 or click Execute → File with echo.
7.If Any Errors Occur:
   ->Review and correct the code.
   ->Save and run it again until it executes successfully.

## CODE 
<img width="1191" height="828" alt="image" src="https://github.com/user-attachments/assets/3f839a62-1625-471b-a88d-7b7077111121" />

## OUTPUT

<img width="759" height="583" alt="image" src="https://github.com/user-attachments/assets/fb9efa7c-2407-4b5b-b6cd-4896712e3012" />

## MANUAL CALCULATION

![WhatsApp Image 2025-11-24 at 10 30 52_8e083478](https://github.com/user-attachments/assets/8294875e-637d-460e-9c37-ea033d0f9a62)


## Result
Thus, the maximum range of a radar system calculated using the Radar Range Equation is successfully verified using Scilab programming.



