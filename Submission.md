Submission follows broadly the same principles as in the [European COVID-19 Forecast Hub](https://github.com/european-modelling-hubs/covid19-forecast-hub-europe) and the [German COVID-19 Hospitalization Nowcast Hub](https://github.com/KITmetricslab/hospitalization-nowcast-hub). Where appropriate we link to the relevant materials, instances where the systems differ are explained in different articles of this wiki.

- We have decided to **accept submissions on Thursday afternoons and Fridays**. Due to this scheme, we only accept submissions where the `forecast_date` is a Thursday (see article [Submission Format](https://github.com/KITmetricslab/RESPINOW-Hub/wiki/Submission-format).

- Submissions need to be made via **GitHub pull request**. These can be made using the [web interface](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Submission-via-website) or the [command line](https://github.com/european-modelling-hubs/covid19-forecast-hub-europe/wiki/Submission-via-command-line).

- For your **initial submission** you will need to
     - Create a [directory for your team](https://github.com/european-modelling-hubs/covid19-forecast-hub-europe/wiki/Creating-a-team-directory) in relevant subfolders of the [submissions](https://github.com/KITmetricslab/RESPINOW-Hub/tree/main/submissions/) folder. For technical reasons we structured things in a way where separate submission files per target are submitted.
     - Add a [metadata file](https://github.com/european-modelling-hubs/covid19-forecast-hub-europe/wiki/Metadata).
     - Add a [license file](https://github.com/european-modelling-hubs/covid19-forecast-hub-europe/wiki/Licensing).

- From then onward, you will just need to place appropriately named csv files into the respective folders and make a pull request.
- Forecasts themselves are submitted as **csv files in a standardized format**. This differs slightly from the one used in the different Forecast Hubs and is detailed [here](https://github.com/KITmetricslab/RESPINOW-Hub/wiki/Submission-format).
- Upon submission, [automated checks](https://github.com/KITmetricslab/RESPINOW-Hub/wiki/Validation-Checks) will run to make sure your files correspond to the technical requirements. If problems occur, hopefully informative error messages will be posted below your pull request.