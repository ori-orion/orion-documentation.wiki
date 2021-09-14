# Note, this is in development and not yet ready for use!!!

# Packages that need building in isolation:

## MongoDB

```
cd ~/orion_ws/src 
git clone https://github.com/strands-project/mongodb_store.git
catkin build mongodb_store
```

## Strands Navigation
```
cd ~/orion_ws/src
git clone https://github.com/strands-project/strands_apps.git
catkin build strands_navigation
```