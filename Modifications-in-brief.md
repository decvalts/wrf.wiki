This is a public repository of the modified version of WRF I used during my phd project. The changes are listed here in case anyone wishes quickly to see how the code was modified. The full source code is also freely downloadable from the github repository.

**November 2014**
* 2D Idealised hill test case. Reads in a custom hill profile from text file. Changes in dyn_em/hill_2d.F.
```fortran
 IF (read_profile.eq.1) THEN
!! Second attempt, using the internal grid/tile indexing
!! Open the file first and create an array,
!! Then read the file off in the do loop
!! Prevent the wrap around read line?
OPEN(unit=10, file="profile_test.txt")
!! Read in the 1D elevation profile
DO i = its,ite
READ (10, *) dist(i, 1), elev(i, 1)
print *, elev(i,1)
END DO
DO j = jts,jte
DO i = its,ite
grid%ht(i, j) = elev(i, 1)
!!READ (10, *) dist(i, j), grid%ht(i, j) !! I think the problem lies here, * advances to next line, but does this carry over each do loop?
!!print *, grid%ht(i, j)
!!CLOSE(10)
grid%phb(i,1,j) = g*grid%ht(i,j)
grid%php(i,1,j) = 0.
grid%ph0(i,1,j) = grid%phb(i,1,j)
END DO
END DO
```