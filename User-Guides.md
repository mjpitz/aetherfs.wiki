**A quick note:** I built AetherFS to be decentralized by default (kinda like docker). That is to say, that a single
agent or command line tool isn't bound to a single upstream hub. Eventually, datasets can be pushed to and pulled from 
different hubs, similar to how you can push and pull docker images from various targets. Currently, when pushing or
pulling datasets, one must specify the `AETHERFS_HOST` environment various to point at the host-port pair of the
AetherFS hub you're communicating with. Once we implement authentication, supporting host-prefix push and pulls should
be easy.

# Running an AetherFS Hub

In order to run an AetherFS hub, you must supply credentials for connecting to a compatible S3 backend.

```
aetherfs run hub \
    --storage_driver s3 \
    --storage_s3_endpoint localhost:9000 \
    --storage_s3_access_key_id minioadmin \
    --storage_s3_secret_access_key minioadmin \
    --storage_s3_bucket aetherfs-data
```

# Pushing datasets into AetherFS

```bash
aetherfs push [options] <path>
```

When pushing a dataset to AetherFS, you need to point the command at a directory that contains your data and at least
one tag. To demonstrate, lets consider a scenario where I might want to push Maxmind's GeoIP data into AetherFS. Maxmind
updates their dataset every two weeks and asks that consumers update their datasets on a fairly regular basis. As a
result, I decide to push two tags: one with the release date of the dataset and another for our "latest" channel.

```
aetherfs push -t geoip:v21.10.20 -t geoip:latest ./geoip
```

AetherFS allows datasets to be scoped to indicate ownership of the dataset.

# Pulling datasets from AetherFS

```
aetherfs pull [options] <path> [dataset...]
```

To pull a dataset from AetherFS, callers need to provide a path where the dataset will be downloaded into, and a list of
datasets to download. AetherFS downloads datasets into directories named after the tag (`<name>.<tag>`) within the
provided output directory. To pull the geoip dataset we discussed in the previous guide:

```
aetherfs pull /var/local/GeoIP geoip:latest
```

This will download the `geoip:latest` dataset into `/var/local/GeoIP/geoip.latest` directory.
