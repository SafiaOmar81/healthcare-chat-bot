## Conda Environment Set up

Use this to create the environment.yaml after installing libraries to your conda environment

```sh
conda env export > environment.yml
```

Use this command to recreate the environment from the environment.yml file

1.
```sh
conda env create -f environment.yml
```

2.
```sh
jupyter notebook
```
