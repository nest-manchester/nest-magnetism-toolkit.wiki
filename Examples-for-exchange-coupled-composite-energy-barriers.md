## Energy barriers for exchange coupled composites #

This example demonstrates the basic functions of the [`energybarrier_ecc.m`](https://github.com/nest-manchester/nest-magnetism-toolkit/blob/master/Energy-Barriers_Coercivity_Demag/Basic-Routines/energybarrier_ecc.m). The function finds the energy barrier for bilayer exchange coupled composite ferromagnetic objects of a cylindrical shape subject to an applied field. The geometry is specified below as an cylinder. Unlike the function calculating single layer energy barriers, the magnetostatic effect between layers must be accounted for. Therefore the shape must be known and in this case is restricted to a cylindrical shape, although other shapes can be added, see end note on `S_factors`. For simplicity demagnetising factors have not been included, see demagnetising factor examples for how to include them. All units are assumed to be in SI units, and dimensions are specified in nm.

Specify the island geometry for both layers, in this a cylinder with the properties:

    a = 8/2; % semi major axis in nm 
    b = a; % semi minor axis in nm
    t_h = 4; %hard layer thickness in nm
    t_s = 2; % soft layer thickness in nm 

    t_tot = t_h + t_s; % total thickness in nm, used for island thickness for single layer, or can use t_h
 
    spacing = 0; % A spacing between layers can be specified in nm, here set to 0 nm

    vol= pi*a.*b.*t_tot;
    area = pi*a*b;
    v_h = pi*a.*b.*t_h; % volume in nm^3
    v_s = pi*a.*b.*t_s;

Specify the magnetic properties for both layers:

    m_h = 1000*1e3;  % hard layer saturation magnetisation in A/m
    m_s = 1400*1e3; % soft layer saturation magnetisation in A/m

    k_h_c = 1.16E+06;   %  hard layer crystalline anisotropy in J/m^3   
    k_s_c = 0.1*1*1e6;    % soft layer crystalline anisotropy in J/m^3   

    j_xc = 5*1e-3; % exchange coupling in J/m^2  

Specify the applied field and field angle, as in the single layer example, field and field angle can be single values or an array of values, but must be the same size.

    h_h = (-8e5:0.8e5:8e5); % negative applied field in A/m 
    h_s = (-5e5:0.5e5:5e5); % negative applied field in A/m 

    theta_H_h = -pi:pi/10:pi;% field polar angle in radians 
    theta_H_s = -pi/2:pi/20:pi/2; % field polar angle in radians 

Now calculate the energy barrier using the energybarrier_ecc.m function. 

    [energy_barrier1, energy_barrier2]= energybarrier_ecc(h_h, h_s, theta_H_h, theta_H_s, j_xc, k_h_c, k_s_c, m_h, m_s,v_h,v_s, area,t_h, t_s, a,spacing)

If you'd prefer the output in terms of k<sub>B</sub>T then:

    kB = 1.3806503*1e-23; % Boltzmann constant in J/T;
    temp = 300; % temperature in Kelvin

    energy_barrier1_kBT = energy_barrier1/(kB*temp); % energy barrier in units of kBT
    energy_barrier2_kBT = energy_barrier2/(kB*temp); % energy barrier in units of kBT

### `S_factors` 

The energy barrier function for ECC structures, uses a function called `S_factors_fast` to include the magnetostatic interaction between layers. These appear as ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq35379.png) and ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq76388.png) in the equation to calculate energy: 

![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq35794.png)
    ![](https://github.com/jetalbot/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_ecc_eq58392.png)

In the [`energybarrier_ecc.m`](https://github.com/nest-manchester/nest-magnetism-toolkit/blob/master/Energy-Barriers_Coercivity_Demag/Basic-Routines/energybarrier_ecc.m) function these S factors are calculated from an integral that assumes both layers are of cylindrical shape. It is possible to calculate for other shapes but the integral used by `S_factors_fast` in [`energybarrier_ecc.m`](https://github.com/nest-manchester/nest-magnetism-toolkit/blob/master/Energy-Barriers_Coercivity_Demag/Basic-Routines/energybarrier_ecc.m) would have to be changed.  
