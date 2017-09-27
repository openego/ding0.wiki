1. Checkout desired version
2. Use [multiple grid districts](https://github.com/openego/ding0/blob/e32b10c5771523f58ecf9e11c7b592cad42858ef/ding0/examples/example_multiple_grid_districts.py) or [multiple grid districts in parallel](https://github.com/openego/ding0/blob/e32b10c5771523f58ecf9e11c7b592cad42858ef/ding0/examples/example_parallel_multiple_grid_districts.py) script, check before
   - _base_path_ for data storage
   - List of MV grid districts to be included in run
3. Generate statistical key figures table for MV and LV grid level and to data directory
Use [a script](https://gist.github.com/gplssm/d879f4a608ffd9d93a47a1cc42a146d9) to extract data from the .pkl files. Therefore, execute this script in the directory where .pkl files are saved.
4. Zip generated data and upload to Zenodo (@gplssm has access to Ding0 Zenodo deposit)

   `tar -czf ding0_data_<ding0-version-tag>_<run_id>.tar.gz <directory-with-pickles>/`

   for example
   
   `tar -czf ding0_data_v0.1.2_20170907112447.tar.gz <path-to-data>/20170907112447/`
5. Determine sample data