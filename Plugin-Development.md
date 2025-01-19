# How to Create a Custom Plugin

## Overview
Custom plugins allow you to extend the functionality of WalletWave. This guide provides instructions to create your own plugin. 

### 1. Create a Plugin File
- Place your plugin file in the `plugins` folder.  

   ```src/WalletWave/plugins```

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

`get_description(self) -> str`
- Provides a brief description of the plugin's functionality.
```python
def get_description(self) -> str:
    return "This plugin takes your wallet to the moon!"
```

`initialize(self, config: dict = None) -> None`
- Initializes the plugin, loads configurations, and prepares resources.
```python
def initialize(self, config: dict = None) -> None:
    self.logger.info("Initializing My Custom Plugin...")
```

`execute(self, data: any) -> any`
- The main logic of your plugin.
```python
def execute(self, data: any = None) -> any:
    self.logger.info("Executing My Custom Plugin...")
    return []
```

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

    def initialize(self, config: dict = None) -> None:
        self.logger.info("Initializing My Custom Plugin...")

    def execute(self, data: any = None) -> any:
        self.logger.info("Executing My Custom Plugin...")
        return []

    def finalize(self) -> None:
        self.logger.info("Finalizing My Custom Plugin...")
```
### Plugin Lifecycle
The plugin lifecycle follows these steps:
> 1. Initialization: Prepares the plugin for execution (loads configs, initialize variables, initial logging, etc)
> 2. Execution: Perform the plugin's main functionality
> 3. Finalization: Clean up resources and finalize operations

## Advanced Topics
Sometimes the default methods just isn't enough to lift your rocket. Utilizing some custom techniques, you can give your plugin some extra lift. 

### 1. Custom Methods and Utilities
To extend functionality, create **Helper Methods**. Encapsulate reusable logic (filtering, parsing, etc.)  

Here is an example of a custom method from the [TopWallets](https://github.com/LetsStartWithPurple/WalletWave/blob/main/src/WalletWave/plugins/top_wallets.py) plugin:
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

