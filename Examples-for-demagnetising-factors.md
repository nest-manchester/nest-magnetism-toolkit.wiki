## Demagnetising factors#
This is an example of the using the [demagfactors.m function](https://github.com/nest-manchester/nest-magnetism-toolkit/blob/master/Energy-Barriers_Coercivity_Demag/Basic-Routines/demagfactors.m) for an elliptic cylinder. An elliptic cylinder has been specified below as a single layer configuration; a truncated elliptic cone or prism could also be specified. All units are assumed to be in SI units, and dimensions are specified in nm.

An elliptic cone is specified by the value `islandgeo`, where 1 is a truncated elliptic cone and 3 is a prism. 

    islandgeo = 2;
    a = 8/2; % semi major axis in nm
    b = a; % semi minor axis in nm
    alpha = 1; % any number will do, used for truncated elliptic cone only, needed to complete island_prop

For single layer case only one thickness must be specified, for ECC two thicknesses must be specified.

    t_tot = 6; % total thickness in nm

Specify magnetic properties of the island and the tolerance of the integration.

    demag_tol = 1e-6; % tolerance used in some integrals of demagnetising factors
    ms = 700e3; % saturation magnetisation in A/m:
    k1 =7.80e5; % in J/m^3 muo*ms*hk/2;  %  crystalline anisotropy constant in J/m^3

Put all the variables in the function. 

    [nxx nyy nzz] = demagfactors(a, b, t_tot, alpha, islandgeo, demag_tol)

The output using these values is then:

    nxx = 0.3115

    nyy = 0.3115

    nzz = 0.3770 

### Demagnetising factors for ECC#
Calculating demagnetising factors for ECC is very similar to single layer, but the properties of both layers must be specified. Now the calculation is done here using the geometry of a truncated elliptic cone. 

    islandgeo = 1; % 1 represents truncated elliptic cone
    a = 12.5/2; % semi major axis in nm
    b = a; % semi minor axis in nm
    alpha = 0.66; % ratio of top to bottom semi major axis

Specify the thickness of both layers and the total thickness. 

    t_h = 4; % hard layer thickness in nm 
    t_s = 2; % soft layer thickness in nm
    spacing = 1; % spacer layer thickness in nm
    t_tot = t_h + t_s + spacing; % total thickness in nm

Specify the magnetic properties of both layers.

    m_h = 1000*1e3; % hard layer saturation magnetisation in A/m
    m_s = 1400*1e3; % soft layer saturation magnetisation in A/m

    k_h = 1.16E+06; % hard layer crystalline anisotropy in J/m^3   % 1 erg/(cm^3)=0.1joules/(m^3)
    k_s = 0.1*1*1e6; % soft layer crystalline anisotropy in J/m^3   % = 1*1e6 erg/cm^3

Specify the tolerance used in the integrals. 

    demag_tol = 1e-6;  % tolerance used in some integrals of demagnetising factors

Put all the variables in the function.

    [nxx_h  nyy_h nzz_h] = demagfactors(a, b, t_h, alpha, islandgeo, demag_tol) % hard layer
    [nxx_s  nyy_s nzz_s] = demagfactors(a, b, t_s, alpha, islandgeo, demag_tol) % soft layer

The output using these values for the hard layer is then:

    nxx_h = 0.2143

    nyy_h = 0.2143

    nzz_h = 0.5714

And the soft layer:

    nxx_s = 0.1319

    nyy_s = 0.1319

    nzz_s = 0.7363


## Energy barriers including demagnetising factors##
### Energy barriers for ECC#

## Coercivity calculation including demagnetising factors#
### Coercivity calculation for ECC#