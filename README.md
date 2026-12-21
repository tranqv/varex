```text
!------------------------------------------------------------------------
! 
!     VARIATIONAL RYDBERG EXCITON MODEL (VAREX) CODES
! 
!     This code performs all numerical calculations for the paper:
!        Variational Approach to Model for Rydberg Excitons
!        in Atomically Thin Semiconductors
!     by 
!        Hoang Ngoc Cam, Tran Vu Dong, Tran Quoc Viet, 
!        Nguyen Quang Hung, and Vladimir A. Osipov.
! 
!     1. To compile this code to produce executable program, 
! 
!        +  using the gfortran compiler, we perform one of 
!           the following commands: 
! 
!           gfortran -O3 -fopenmp                main_varex.f -o a.exe 
!           gfortran -O3 -fopenmp -march=native  main_varex.f -o a.exe 
! 
!        +  using the ifort compiler, we perform one of 
!           the following commands: 
! 
!           ifort -O3 -qopenmp         main_varex.f -o a.exe 
!           ifort -O3 -qopenmp -xHost  main_varex.f -o a.exe 
! 
!        Then, we should have "a.exe" the executable program.
!
!     2. To read its usage:
!           ./a.exe 
!
!     3. To run in serial (with single thread):
!           OMP_NUM_THREADS=1 ./a.exe ivf=0 m=0 nmax=11 eps1=4.5 eps2=4.5 cname="wse2"
!
!        To run in parallel with 2 threads:
!           OMP_NUM_THREADS=2 ./a.exe ivf=0 m=0 nmax=11 eps1=4.5 eps2=4.5 cname="wse2"
! 
!        To run in parallel with full threads:
!           ./a.exe m=0 nmax=15 ivf=0 eps1=4.5 eps2=4.5 d=0.7 eps=15.3 mur=0.2
!           ./a.exe m=1 nmax=15 ivf=0 eps1=4.5 eps2=4.5 d=0.7 eps=15.3 mur=0.2
!           ./a.exe m=0 nmax=15 ivf=1 eps1=4.5 eps2=4.5 d=0.7 eps=15.3 mur=0.2
!           ./a.exe m=1 nmax=15 ivf=1 eps1=4.5 eps2=4.5 d=0.7 eps=15.3 mur=0.2
!       
!     +  We explain arguments in the following command (basic mode):
!       
!        ./a.exe ivf=0 m=0 nmax=11 eps1=3.8 eps2=1.0 d=0.646 eps=16.8 mur=0.35 
! 
!        ivf=0          to define the potential functions:
!                       +  ivf=0, V=V_eh,
!                       +  ivf=1, V=V_RK.
!        m=0            to define the index m, e.g., m=0,1,2,..., then  
!                       E_{nm}, R_{nm} are calculated for that m.
!        nmax=11        to define the max index of n, m+1<=n<=nmax
!        eps1=4.5       to define epsilon1=4.5,
!        eps2=4.5       to define epsilon2=4.5, the dielectric constants
!                       of two slabs of other materials.
!        d=0.646        to define the thickness of semiconductor sheet
!        eps=16.8       to define the dielectric constant epsilon=16.8
!        mur=0.35       to define the exciton reduced mass, i.e.: 
!                       mu_r = mur * m_0, where mur is dimensionless quantity.
! 
!     +  We explain more options (advanced mode), as follows: 
!        
!        flag_dnm=T     to compare Dnm obtained from two methods
!        flag_ortho=T   to check <Rnm Rnm> for various lambda
!        flag_fobj=T    to check <Rnm H_r Rnm> vs lambda, given m,n
!        flag_ord=T     to check accuracy of <Rnm H_r Rnm>
!        flag_eq7=T     to check Eq. (7) 
!        cname='mose2'  to define d=0.70 epsilon=16.8 mur=0.35
!             ='mos2'             d=0.65 epsilon=15.4 mur=0.275 
!             ='wse2'             d=0.70 epsilon=15.3 mur=0.2   
!             ='ws2'              d=0.70 epsilon=14.0 mur=0.175
!                       cname determines the prefix of output filename. 
!                       By default, cname='varex'. 
!     +  Full list of options can be found in the subroutine read_arg. 
! 
!     For ivf=0 and m=0, the default case name and output filename 
!     are given by
!        cname='varex'
!     and 
!        varex_output_v0_m0.txt 
!     respectively, where "v0" and "m0" stand for the setting:
!     +  ivf = 0 (the potential function is V=V_eh), and  
!     +  m = 0 (for m+1 <= n <= nmax).
! 
!     We can define cname by, e.g., cname='my_case', in the 
!     command line running this propgram. Then the output file
!     name will be changed accordingly, e.g., "my_case_output_v0_m0.txt".  
!------------------------------------------------------------------------
   ./a.exe ivf=0 m=0 nmax=11 eps1=4.5 eps2=4.5 cname="ws2"
```
