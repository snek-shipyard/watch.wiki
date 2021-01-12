# Get watch up and running
To run your own version of watch you have to follow the tutorial https://github.com/snek-shipyard/ohrwurm/wiki/Get-Elasticsearch-up-and-running/_edit first, to set up the required backend.

If the backend is running the following steps are recommended to set up and run watch.

## Cloning the repository
The repository can be cloned from here `https://github.com/snek-shipyard/watch.git`.

## Installing required packages
The project requires MDB you can either:

Purchase MDB React Pro

-   Download the zip folder and extract it
-   Move the `mdbreact-X.XX.X.tgz` to the local copy of this repository

or use MDB React Free

-   Update "mdbreact" in `package.json` to the latest version of MDB (such as 4.19.0)
-   After installing, make sure to exclude all elements that require MDB React Pro

The other packages are installed with the `npm install` command.

## Configure service
The application supports multiply projects, to define which project you run the `serviceRegistry.json` has to be modified.
```
{
  "ohrwurm": [
    {
      "url": "https://ohrwurm.snek.at/graphql",
      "title": "ohrwurm.snek.at",
      "options": []
    }, {
      "url": "https://ohrwurm.snek.at/graphql",
      "title": "ohrwurm.snek.at 2",
      "options": []
    }
  ]
}
```

## Start the application
The application can be started local using the `npm start` command or build local using the `npm build` command.
