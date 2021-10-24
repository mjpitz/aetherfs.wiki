```bash
aetherfs push [options] <path>
```

When pushing a dataset to AetherFS, you need to point the command at a directory that contains your data and at least
one tag. To demonstrate, lets consider a scenario where I might want to push Maxmind's GeoIP data into AetherFS. Maxmind
updates their dataset every two weeks and asks that consumers update their datasets on a fairly regular basis. As a
result, I decide to push two tags: one with the release date of the dataset and another for our "latest" channel.

```
aetherfs push -t @maxmind/geoip:v21.10.20 -t @maxmind/geoip:latest ./geoip
```

AetherFS allows datasets to be scoped to indicate ownership of the dataset.
