# spawn\_server

scikitplot.mlflow.spawn\_server(*cfg*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_server.py#L418)
:   Spawn an MLflow server subprocess.

    Parameters:
    :   **cfg**ServerConfig
        :   Server configuration.

    Returns:
    :   SpawnedServer
        :   Handle to the spawned server.

    Raises:
    :   MlflowServerStartError
        :   If the configured port is not free or the process fails to start.

    Parameters:
    :   **cfg** ([*ServerConfig*](scikitplot.mlflow.ServerConfig.html#scikitplot.mlflow.ServerConfig "scikitplot.mlflow.ServerConfig"))

    Return type:
    :   [SpawnedServer](scikitplot.mlflow.SpawnedServer.html#scikitplot.mlflow.SpawnedServer "scikitplot.mlflow.SpawnedServer")