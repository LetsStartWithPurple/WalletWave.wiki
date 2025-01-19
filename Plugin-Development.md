# How to Create a Custom Plugin

## Overview
Custom plugins allow you to extend the functionality of WalletWave. This guide provides instructions to create your own plugin. 

### 1. Create a Plugin File
- Place your plugin file in the `plugins` folder.  

   ```src/WalletWave/plugins```
- Name your file based on [PEP 8 naming conventions](https://peps.python.org/pep-0008/#package-and-module-names) (e.g. `custom_plugin.py`). WalletWave will automatically scan the `plugins` folder for any .py files. 

### 2. Import Required Modules
Every plugin should include the following imports.  
```python
from WalletWave.plugins.utils.plugin_interface import PluginInterface
from WalletWave.repositories.gmgn_repo import GmgnRepo
from WalletWave.config import ConfigManager
from WalletWave.utils.logging_utils import setup_logger
```
- `PluginInterface`: The base interface for all plugins.
- `GmgnRepo`: Provides access to the GMGN repository for wallet and token data.
- `setup_logger`: Sets up logging for debugging and information logs.
- `ConfigManager`: Manages configuration settings. 

### 3. Define Your Plugin Class
- Create a new Python class that inherits from `PluginInterface`.
- Implement the abstract methods required by the interface.  

**Example:**
```python
class MyCustomPlugin(PluginInterface):
    def __init__(self, config_manager: Config manager):
        super().__init__(config_manager)
        self.logger = setup_logger("MyCustomPlugin")
```

### 4. Implement Abstract Methods
Your plugin must implement the following methods:  

`get_name(self) -> str`
- Returns the name displayed in the plugin menu.
```python
def get_name(self) -> str:
    return "My Custom Plugin"
```

`get_version(self) -> str:`
- Provides the plugin version. Utilize [Semantic Versioning](https://semver.org/) when updating your plugin.
```python
def get_version(self) -> str:
    return "1.0.0"
```

`get_description(self) -> str`
- Provides a brief description of the plugin's functionality.
```python
def get_description(self) -> str:
    return "This plugin takes your wallet to the moon!"
```

`initialize(self) -> None`
- Initializes the plugin and prepares resources.
```python
def initialize(self) -> None:
    self.logger.info("Initializing My Custom Plugin...")
```

`execute(self) -> any`
- The main logic of your plugin.
```python
def execute(self) -> any:
    self.logger.info("Executing My Custom Plugin...")
    return []
```

When a plugin's `execute` method returns data, it is automatically sent to the **FileUtils** module for exporting. By default, data is exported in CSV format. 

How it works:

1. The execute() method processes the plugin's logic and returns data:
```python
def execute(self) -> any:
    result = [...] # Your processed data
    return result
```

2. The returned data is passed to the `export_data()` method of the `WalletWave` class (this is hard coded in the main class):
```python
def export_data(self, data, export_format='csv':
    self.file_utils.export_wallet_data(data, export_format=export_format)
```

3. FileUtils saves the data in the specified format in the `src/WalletWave/data` folder.

This is how you export your data in your plugins. See more information about this in the [Handling Execute Data](https://github.com/LetsStartWithPurple/WalletWave/wiki/Plugin-Development/_edit#handling-execute-data) section.  

`finalize(self) -> None`
- Cleans up resources after execution.
```python
def finalize(self) -> None:
   self.logger.info("Finalizing My Custom Plugin...")
```
 
### Example of Default Structure
```python
from WalletWave.plugins.utils.plugin_interface import PluginInterface
from WalletWave.repositories.gmgn_repo import GmgnRepo
from WalletWave.config import ConfigManager
from WalletWave.utils.logging_utils import setup_logger


class MyCustomPlugin(PluginInterface):
    def __init__(self, config_manager: ConfigManager):
        super().__init__(config_manager)
        self.logger = setup_logger("MyCustomPlugin")

    def get_name(self) -> str:
        return "My Custom Plugin"

    def get_description(self) -> str:
        return "This plugin takes your wallet to the moon!"

    def get_version(self) -> str:
        return "1.0.0"

    def initialize(self, config: dict = None) -> None:
        self.logger.info("Initializing My Custom Plugin...")

    def execute(self, data: any = None) -> any:
        self.logger.info("Executing My Custom Plugin...")
        # plugin logic
        return []

    def finalize(self) -> None:
        self.logger.info("Finalizing My Custom Plugin...")
```
### Plugin Lifecycle
The plugin lifecycle follows these steps:
> 1. Initialization: Prepares the plugin for execution (loads configs, initialize variables, initial logging, etc)
> 2. Execution: Perform the plugin's main functionality
> 3. Finalization: Clean up resources and finalize operations

## Handling Execute Data
The `execute()` method is the core of your plugin. This is where all processing logic happens. Understanding how to handle the output data is critical for integrating with WalletWave's life-cycle. 

### Input Data
Each plugin operates as a self-contained module and retrieves all necessary settings and resources internally, see Plugin Configuration Management.

### Output (Return value)
The `execute` method's return value is muy importante, as WalletWave automatically sends it to the **FileUtils** module for exporting. (Unless export is turned off by the user)

**What You Can Return**
- A list of dictionaries
```python
data = [
{"wallet_address": "0x678", "wallet_tag": "smart_degen"}, 
{"wallet_address": "0x123", "wallet_tag": "snipe_bot"}, 
]
```
- A list of Dataclasses
```python
from dataclasses import dataclass

@dataclass
class WalletData:
    wallet_address: str
    wallet_tag: str
    winrate: float

def execute(self) -> list:
    self.logger.info("Executing My Custom Plugin...")
    data = [
        WalletData(wallet_address="0x678", wallet_tag="smart_degen", winrate=0.80),
        WalletData(wallet_address="0x123", wallet_tag="snipe_bot", winrate=0.90),
    ]
    return data
```
- If your plugin generates a single result (e.g., a single dictionary), you must wrap it in a list:
    ```python
    data = [{"wallet_address": "0x678", "wallet_tag": "smart_degen", "winrate": 0.85}]
    ```

**Workflow of Returning Data**
1. Process data in `execute`:
    - Perform the main plugin logic
    - Structure the output data
2. Export the data:
    - If `enable_export` is set to `False` in the `config.yaml` file, the export process will be skipped. If set to `True` (which is default) the data will be exported automatically.
    - The returned data is passed to the `export_data` method in the WalletWave class.
    - By default, data is saved in CSV format in the `src/WalletWave/data` folder. 

**Things to keep in mind**
- Validate Output Data:
    - Make sure your returned data matches the expected format for export
- Handle Large Data:
    - If your plugin process large datasets, consider chunking or limiting the output size
- Log Everything:
    - Use `setup_logger` functions to log key steps  

**Example**
```python
def execute(self) -> any:
    self.logger.info("Executing My Custom Plugin")
    self.logger.info("Creating Export Data...")
    data = [
        {"wallet_address": "x567", "winrate": .80},
        {"wallet_address": "x678", "winrate": .32}
    ]
    return data
```

## Advanced Topics
Sometimes the default methods just isn't enough to lift your rocket. Utilizing some custom techniques can give your plugin some extra lift. 

### 1. Custom Methods and Utilities
To extend functionality, create **Helper Methods**. Encapsulate reusable logic (filtering, parsing, etc.). These functions are not part of the `PluginInterface` abstract methods, but will definitely enhance your plugin. 
   
Here is an example of a custom method from the [TopWallets](https://github.com/LetsStartWithPurple/WalletWave/blob/main/src/WalletWave/plugins/top_wallets.py) plugin that filters wallets based on their `winrate`:
```python
def filter_by_winrate(self, wallet_tuples: List[tuple]) -> List[dict]:
    """
    Filters wallets based on win rate and converts the result to a list of dictionaries.

    :param wallet_tuples: List of tuples (wallet_activity, wallet_address).
    :return: List of dictionaries with filtered wallet data.
    """
    filtered_wallets = []

    for wallet_activity, wallet_address in wallet_tuples:
        winrate = wallet_activity.wallet_data.winrate
        if winrate is not None and winrate >= self.win_rate:
            wallet_dict = wallet_activity.to_summary(wallet_address)
            filtered_wallets.append(wallet_dict)
            self.logger.info(f"Wallet {wallet_address} passed with winrate: {winrate}.")
        else:
            self.logger.info(f"Wallet {wallet_address} failed with winrate: {winrate}.")

    return filtered_wallets
```

### Custom Summaries
If your plugin process any sort of data, you might need a custom summary function to structure or transform your complex data before returning or exporting it. Here's an example:
```python
def custom_summary(wallet_address, wallet_data):
    """
    Generates a custom summary for a wallet.
    
    :param wallet_address: The address of the wallet.
    :param wallet_data: Wallet data containing various metrics.
    :return: A dictionary summarizing wallet performance.
    """
    return {
        "wallet_address": wallet_address,
        "realized_profit": wallet_data.realized_profit,
        "followers_count": wallet_data.followers_count,
        "winrate": wallet_data.winrate,        
    }
```
You would then call the `.to_summary` function and pass your `custom_summary` function like this:
```python
for wallet in top_wallets:
    wallet_address = wallet.wallet_address
    wallet_activity = self.analyze_wallet_activity(wallet_address, period=self.timeframe)

    # store wallet data
    data = wallet_activity.to_summary(
        wallet_address, summary_func=custom_summary
    )

    return data
```

