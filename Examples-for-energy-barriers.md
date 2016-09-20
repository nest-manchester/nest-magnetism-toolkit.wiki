## Energy barriers#

This example demonstrates the basic functions of the energybarrier.m function. The function finds the energy barrier single layer an arbitrary ferromagnetic shape subject to an applied field, the function requires a known applied field and angle, and the objects anisotropy, saturation magnetisation and volume. The geometry is specified below as an cylinder. However, it is not necessary to specify a shape unless also calculating demagnetising factors, see [demagnetising factor examples](https://github.com/nest-manchester/nest-magnetism-toolkit/wiki/Examples-for-demagnetising-factor). All units are assumed to be in SI units, and dimensions are specified in nm.

    a = 8/2; % semi major axis in nm
    b = a; % semi minor axis in nm`
    t_tot = 6; % total thickness in nm
    vol= pi*a.*b.*t_tot; %volume

Specify the magnetic properties:

    ms = 700e3; % saturation magnetisation in A/m
    k1 =7.80e5; % crystalline anisotropy in J/m^3 

Specify the applied field and field angles, they can be single values or an array of values, but must be the same size.

    h = (-8e5:1.6e5:8e5);% applied field in A/m
    theta_H = -pi/2:(pi/10):pi/2; % field polar angle in radians 

Now send all the values to the energy barrier function and output the energy barrier values in Joules. 

    [energy_barrier1, energy_barrier2] = energybarrier_sl(h, theta_H, k1, ms, vol);

Plotting:

    fontsiz= 30; 
    fontsiz_text= 10; 
    fontsiz_leg=10; 
    linewid= 5; 
    markersizb=10;


    figure(1)
    clf 
    grid on
    hold on
    set(gca, 'FontSize',fontsiz)

    xlabel('Applied Field (A/m)','FontSize',fontsiz);
    ylabel('Energy Barrier (J)','FontSize',fontsiz);
    plot(h, energy_barrier1,'-o','LineWidth',linewid,'Color','red','MarkerSize',markersizb,'MarkerFaceColor','red');
    plot(h, energy_barrier2,'-o','LineWidth',linewid,'Color','blue','MarkerSize',markersizb,'MarkerFaceColor','blue');
    plot_leg = legend('Energy barrier 1','Energy barrier 2');   
    set(plot_leg,'FontSize',fontsiz);

![](https://github.com/nest-manchester/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_example_01.png)

If you'd prefer the energy barrier to be output in units of k<sub>B</sub>T. Specify the Boltzmann constant and temperature:

    kB = 1.3806503*1e-23; % Boltzmann constant in J/T;
    temp = 300; % temperature in Kelvin

And divide the energy barrier by k<sub>B</sub>T:

    energy_barrier1_kBT = energy_barrier1/(kB*temp) % energy barrier in units of kBT
    energy_barrier2_kBT = energy_barrier2/(kB*temp) % energy barrier in units of kBT

![](https://github.com/nest-manchester/statistical_BPM_write_error_model/blob/master/Images/EnergyBarrier/energybarrier_sl_example_02.png)