this folder has all the photos for the photography portfolio. they are gitignored to not make the repo massive but are here on my laptop.
i use hccdn-cli by me to upload them

from the main directory:

```hccdn-cli up ./photos --optimise="full,360" --output="./src/photography.json"```

This will make 360p and full res variants (in webp), and output the manifest file once its done. 
if files are already uploaded, it will reuse them as long as my hccdn-cli database stays intact on my laptop