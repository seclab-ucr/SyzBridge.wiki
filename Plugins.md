ExpBridge provides a comprehensive interface for reproducing upstream kernel bugs. It can easily integrate with existing bug assessment tools, as a form of a standalone plugin of ExpBridge.

In fact, all the current functionalities of ExpBridge (reproducing bugs on downstream, extracting kernel trace, automatically tuning the original PoCs, etc.) were implemented as one or more plugins. Plugins can share data with each other and collaborate with other plugins. ExpBridge also provides rich API for common functionalities, such as launching VM, detecting kernel crashes, etc.

# Workflow

A blank plugin the following entries: 

- `prepare()` is a common entry to prepare a plugin. It has no arguments, users are able to pass customized arguments through ExpBridge [configuration]() file. `prepare()` function can pass arguments to `prepare_on_demand()` if necessary.

- `prepare_on_demand()` is used to setup variables and conditions. It's also handy when you are testing a plugin by passing the arguments directly to the plugin without a config file.

- `success()` can only be called once for each case. It makes the current case move to the `succeed` category.

- `run()` is the main entry of a plugin. It's where you implement the main functionality of your plugin. It returns `True` to create a success stamp, otherwise, no stamp will be created.

- `generate_report()` executes after `run()` returns `True`.

- `cleanup()` executes after plugin is finished.

```
from plugins import AnalysisModule

class Template(AnalysisModule):
    NAME = "Template"
    REPORT_START = "======================Template Report======================"
    REPORT_END =   "==================================================================="
    REPORT_NAME = "Report_Template"
    DEPENDENCY_PLUGINS = []

    def __init__(self):
        super().__init__()
        
    def prepare(self):
        plugin = self.cfg.get_plugin(self.NAME)
        if plugin == None:
            self.err_msg("No such plugin {}".format(self.NAME))
        try:
            self.greeting = int(plugin.greeting)
        except AttributeError:
            self.err_msg("Failed to get greeting")
            return False
        return self.prepare_on_demand()
    
    def prepare_on_demand(self):
        self._prepared = True
        return True
    
    def success(self):
        return self._move_to_success

    def run(self):
        """
        do something
        True: plugin return successfully
        False: something goes wrong, stamp will not be created
        """
        self.logger.info("Hello you, {}".format(self.greeting))
        return True
    
    def generate_report(self):
        final_report = "\n".join(self.report)
        self.info_msg(final_report)
        self._write_to(final_report, self.REPORT_NAME)
    
    def _write_to(self, content, name):
        file_path = "{}/{}".format(self.path_case_plugin, name)
        super()._write_to(content, file_path)

    def cleanup(self):
        super().cleanup()
```

![](https://github.com/plummm/ExpBridge/blob/master/tutorial/plugini_workflow.png?raw=true)

# API Reference

## Plugin

 ### `class AnalysisModule()`

- #### `name`
    `name` is the string of plugin name

- #### `analyzor`
    `analyzor` is the instance of current plugin


- #### `init(self, manager)`
    `init()` passes `manager` to the plugin. The `manager` contains all necessary info of the current case, including *case hash*, *config*, *logger*, *case path* and *etc*.
    `init()` is called automatically by the *deployer* whenever a plugin is loaded.

- #### `setup(self)`
    `setup()` sets the plugin path and creates the plugin work folder in the case directory. It also prepares the plugin logger.

- #### `install_analyzor(self, analyzor)`
    `install_analyzor()` installs the next plugin. It's automatically called by the *deployer*.

- #### `run(self)`
    `run()` eventually executes the plugin's `run()` function. Once the plugin has finished running, it dumps the results to the plugin folder, and procceed the cleanup process.

- #### `prepare(self)`
    `prepare()` checks whether the dependencies has met. If it does, procceed the `prepare()` of the plugin.

- #### `generate_report(self)`
    `generate_report()` generates the plugin report in the plugin folder.

- #### `success(self)`
    `success()` calls the plugin's `success()`.

- #### `create_stamp(self)`
    `create_stamp()` generates the *finish stamp* for the plugin.

- #### `check_stamp(self)`
    `check_stamp()` checks whether the plugin has a *finish stamp*

- #### `null_results(self)`
    `null_results()` resets the *finish* and *results* of the plugin

- #### `plugin_finished(self, plugin_name)`
    `plugin_finished()` returns whether a plugin has finished successfully.

- #### `plugin_capable(self, plugin_name)`
    `plugin_capable()` returns whether a plugin is enabled.

- #### `cleanup(self)`
    pass

- #### `dump_results(self)`
    `dump_results()` generates a `results.json` in the plugin folder.

- #### `build_mainline_kernel(self, commit=None, config=None, image=None, gcc_version=None, kernel=None, patch="", keep_ori_config=False, extra_cmd="", kernel_repo="", branch="")`
    `build_mainline_kernel()` controls the building process of a upstream kernel. `commit` specifies the git commit of the kernel source. If `commit` is `None`, it uses the case kernel commit. `config` links to a url of a kernel config that is used for compilation. If `config` is `None`, it uses the case kernel config. `image` specfies the image name, e.g., *stretch*. `gcc_version` is decided by case report date unless if it's `None`. `kernel` can be *upstream*, *net*, *linux-next* and etc. It will be set by the case if it's not specified. `patch` points to a path of a kernel patch, it will be apply to the source code if it's a valid patch. If `keep_ori_config` is `True`, the kernel config will not be changed. `extra_cmd` will be executed before compiling the kernel. `kernel_repo` is a url to a Linux kernel repo if it's need to be specified. `branch` indicates a particular branch of Linux kernel source code.

- #### `err_msg(self, msg)`
    `err_msg()` logs an error message.

- #### `info_msg(self, msg)`
    `info_msg()` logs a info message

- #### `debug_msg(self, msg)`
    `debug_msg` logs a debug message




