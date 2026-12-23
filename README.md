![DogeCash API Server repository](assets/dogecash-wallet-staking-proof-of-stake-desktop-app-banner.png)

# DogeCash API Server

A Python REST API service that serves DOGEC blockchain data over HTTP for the explorer and ecosystem tools.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


> The downloads above are the companion DogeCash Wallet desktop app; this repository is the Python API service that supports DOGEC data tools.

## What this repository does

The api-server repository holds a small Python RESTful API service that sits between a DogeCash node and the tools that need chain data. It connects to a local DogeCash node over RPC, caches the results for a configured number of seconds, and returns JSON responses with three fields: a result, an error message when something goes wrong, and an id that identifies the server. The service is written in Python and runs from a single entry file with a settings module in the project root. Page sizes for block and transaction listings are part of that settings module, so the API can return short lists for a web front end or larger lists for analysis tools. The project is part of the DogeCash account and supports the same ecosystem as the DogeCash block explorer.

The service keeps its settings in one Python module instead of environment files, so an operator can read and change every value in one place. The cache lifetime is counted in seconds, which lets a busy front end ask for the same block twice without sending two RPC calls to the node. The block and transaction page sizes control how many rows each list response returns, and the debug flag prints request details while the service is tested. The project is small on purpose: one entry file, one requirements file and one server package are enough to run it on the same machine as a DogeCash node.

## Who uses it

The service is built for the DogeCash block explorer and for ecosystem tools that need chain data without opening an RPC connection to a node themselves. A block explorer front end can ask the API for blocks, transactions and address data instead of talking to the node directly, which keeps node credentials on the server. Developers who build wallets, dashboards or monitoring scripts can use the same endpoints for DOGEC chain information. Node operators who want a read-only data layer beside their wallet can run the service on the same machine as the node and expose only the API port to the tools that need it. Because every response repeats the result, error and id fields, a client can handle success and failure with one code path for all endpoints.

## Setup

The service needs Python 3 with pip, a running DogeCash node with RPC access enabled, and a configuration file in the project root. The repository ships a requirements file that lists the Python packages the service imports.

1. Confirm Python 3 and pip are installed on the machine.
2. Install the packages listed in requirements.txt with pip.
3. Create config.py in the project root with the settings the service reads.
4. Start the service with Python and the app.py entry file.
5. Point the client tool at the host and port chosen in the configuration.

The configuration module holds the server id, the cache lifetime in seconds, a secret value for the API, the local node RPC endpoint written as user, password, host and port, the listen host and port, a debug flag, and the block and transaction page sizes. Keep the secret and the node RPC credentials on the server and out of any client that only reads the API. The response format stays the same for every endpoint: result holds the requested data, error explains a failed request, and id repeats the configured server id. Amount values in the API follow the base unit of the DogeCash chain, so a client converts them to DOGEC for display.

## Running the API beside a DogeCash node

The DogeCash node is the source of truth for the service. It must be running, synced and reachable over RPC from the Python process, and the endpoint setting must carry valid node credentials. A common layout puts the API service and the node on one server: the node keeps its network port for peers, the API listens on a separate port for client tools, and only the API port is opened to the tools that need it. Because the API only reads chain data, the node credentials stay in the configuration module and never appear in a client response. If the node restarts, the service reconnects on the next request and returns an error field while the node is unavailable. This layout keeps the explorer responsive and keeps node access under the operator's control.

## Contents

- **app.py** is the service entry point that starts the HTTP server and routes requests.
- **requirements.txt** lists the Python packages the service needs.
- **server/** holds the modules that talk to the DogeCash node and format responses.
- **LICENSE.md** contains the license text for this repository.
- **README.md** is this page.

## Documentation and license

For the companion desktop wallet, releases and guides, start at the [DogeCash Wallet main repository](https://github.com/dogec-project/dogecash-wallet) and the [latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest). The block explorer that consumes this data lives in the [DogeCash Explorer repository](https://github.com/dogec-project/dogecash-explorer). The api-server repository is released under the MIT license.
