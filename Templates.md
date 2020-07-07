All existing domains on my Instance:

{{ states | groupby('domain') | map(attribute='0') | list | join('\n') }}



***
