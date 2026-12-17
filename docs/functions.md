<!-- markdownlint-disable MD013 -->
<!-- Long lines in the table are fine -->

# Functions

These are the functions of `raket`.

Function | Description
---------|------------
`check_project_folder_name` | Check if `project_folder_name` ends with \code{razzo_project
`check_raket_params` | Check if the `raket_params` are valid raket parameters.
`check_raket_params_filenames` | Check is a `raket_params` hold Peregrine-friendly filenames that follow the `raket` naming convention.
`check_raket_params_list_elements` | Check if the `raket_params` is a list with all the required elements
`check_raket_paramses` | Check if the argument is a list of `raket_params`
`check_sampling_method` | Checks if the `sampling_method` is a valid sampling method. See \link{rkt_get_sampling_methods
`collect_pbd_params` | Collect the PBD parameters from a `raket` experiment
`create_fig_1` | Plot violin plot
`create_files_raket_paramses` | Creates the parameter files in the article for the general exploration
`create_general_params_set` | Creates the parameter set for the general exploration
`create_general_pbd_paramses` | Create the general PBD parameter sets
`create_input_files_general` | Creates the parameter files in the article for the general exploration
`create_input_files_sampling` | Creates the parameter files in the article for the general exploration
`create_input_files_test` | Creates the parameter files in the article for the general exploration
`create_params_raket` | Create the parameters for one experiment. Run one point of the experiment
`create_params_set` | Create the set of parameters to use, for each of the two experiment types
`create_pbd_params_file` | Collect all PBD parameters of a `raket_werper` run and put these in one `.csv` file called `results/pbd_params.csv`
`create_pbd_sim_out_file` | Create the file to store the results of a PBD sim
`create_raket_params` | Create the parameters for one experiment. Run one point of the experiment
`create_sampling_params_set` | Create the set of parameters for the experiment to measure the effect of sampling
`create_test_params_set` | Create the parameter set used in testing
`create_test_pbd_params` | Creates testing PBD params, using \link[becosys]{create_pbd_params
`create_test_pbd_paramses` | Create testing PBD parameter sets
`create_test_raket_params` | Create a test `raket_params`
`create_true_tree_file` | Create the file for the true tree
`get_raket_path` | Get the full path of a file in the `inst/extdata` folder
`nltt_files_to_csv` | Collect all nLTT values from `_nltts.RDa` files
`rkt_are_viable` | Are these viable parameter combinations?
`rkt_create_data_frame` | Create a skeleton data frame for each data set
`rkt_get_experiment_types` | Get the types of experiments.
`rkt_get_ext_rates` | Get the extinction rates used in this research Old values: { 0.0, 0.1, 0.2, 0.4 }
`rkt_get_max_n_cols` | Get the number of columns each dataset must maximally have. Together with \code{`rkt_get_max_n_rows`}, the size of a data frame is determined. A data frame of such size is tested to fit in memory twice.
`rkt_get_max_n_rows` | Get the number of rows each dataset must maximally have. Together with \code{`rkt_get_max_n_cols`}, the size of a data frame is determined. A data frame of such size is tested to fit in memory twice.
`rkt_get_n_param_combos` | Get the number of parameter combinations
`rkt_get_n_params` | Get the number of parameters used in this research, for example, speciation completion rate, speciation initiation rate of a good species, etc.
`rkt_get_n_replicates` | Get the number of replicates per parameter combination. This number is limited by multiple factors
`rkt_get_sampling_methods` | Get the sampling methods used
`rkt_get_spec_init_rates` | Get the speciation initiation rates used in this research Old version: { 0.1, 0.5, 1.0 }
`rkt_is_viable` | Is this a viable parameter combination?
`rkt_run` | Run one point of the experiment
`rkt_run_from_file` | Run a 'raket' experiment from a filename
`run_raket` | Run one point of the experiment
`run_raket_from_file` | Run a raket experiment from a filename
`to_long` | Convert a data frame from short to long form
