# Use the shared instance runner for Dione CI

Run build and deployment on runner-latest, using its existing Node toolchain and
persistent npm cache instead of a separate personal runner and Node image.
Pull requests now execute the existing connector tests and Dione checks/tests/
build. Activation remains limited to pushes to main, after a successful build.
No application behavior or deployment credential is changed.
