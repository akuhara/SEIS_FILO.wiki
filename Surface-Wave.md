Surface wave dispersion curves are calculated by the method of Saito and Kabasawa (1993), an improved version of the Thomson-Haskell matrix method. As is the case for other methods, it searches dispersion relation in the frequency (f)-phase velocity (c) domain by looking for zeros in a characteristic function. The SEIS_FILO programs involve several parameters that control the search process. 

## Root search process
The search begins with the evaluation of the characteristic function at (f, c) = ([fmin](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#fmin) c_min). This evaluation proceeds with an increment for c by dc until we obtain [n_mode](https://github.com/akuhara/SEIS_FILO/wiki/Parameter-List#n_mode)+1 zero crossings.  

