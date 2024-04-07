Argument Templates can be generated in the JSON and KDL formats for exporting Cova Arguments to another program to use however you see fit. This could be helpful supporting additional Help Doc and Tab Completion Script formats, or potentially importing these Arguments to other projects and programming languages.

# Examples
- [Cova Demo Argument Templates](https://github.com/00JCIV00/cova/tree/main/examples/cova_demo_meta/arg_templates/)
- [Basic App Argument Templates](https://github.com/00JCIV00/cova/tree/main/examples/basic_app_meta/arg_templates/)

# Configuration
Help Docs are configured with the `cova.generate.ArgTemplateConfig` struct which can be set up directly in the Meta Doc Config using the `cova.generate.MetaDocConfig.arg_template_config` field. Within the Config, there are self-explanatory fields for configuring the following categories:
- Generated Filepath
- Project Info
- Argument Inclusion Toggles

# Usage
## JSON
The JSON format has no specific usage. Its use-case stems from [this discussion](https://github.com/00JCIV00/cova/issues/41), but the format is flexible enough to be used nearly anywhere.

## KDL
This format is designed based on the [usage](https://github.com/jdx/usage) tool/spec. More details can also be found [here](https://usage.jdx.dev/).