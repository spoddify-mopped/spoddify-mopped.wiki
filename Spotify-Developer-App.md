To use Spoddify Mopped a Spotify developer app is required. This guide provides step-by-step instructions on how to create one.

1. Go to the [Spotify developer dashboard](https://developer.spotify.com/dashboard/login) and login with your spotify account.

2. Click on _Create an App_ a fill out the form.

<p align="center">
  <img src="https://user-images.githubusercontent.com/36125892/154861855-4c21146e-08fc-4472-b8f1-9ae5e5027eed.png" alt="Create an App" height="500px" />
</p>

3. Click on _Edit Settings_ and fill in a _Redirect URI_ confirm with _Add_.
   * This might be the local ip of your host
   * e.g. `http://localhost:8080/api/callback`
   * `/api/callback` is always this path

<p align="center">
  <img src="https://user-images.githubusercontent.com/36125892/154861963-5349ef2c-9937-42f1-ba88-a3f49c33597f.png" alt="Create an App" height="1000px" />
</p>

4. Save the settings.

5. Click on _Show Client Secret_ and copy the _Client ID_ and the _Client Secret_.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36125892/154862141-086dc109-f435-4c7d-9626-2ca5c0613ee6.png" alt="Create an App" height="150px" />
</p>

Configure the Spoddify Mopped with the obtained _Client ID_ and the _Client Secret_. You might want to change the Redirect Base URI as well.

More information about _Config via File_ can be found [here](https://github.com/spoddify-mopped/spoddify-mopped/wiki/Config-File). 