# Developer Guide

## Code conventions

### Configuration file
When adding new configuration parameters to the bbb-webrtc-sfu application, developers must:
1. Add the new configuration parameter to the [example config file](https://github.com/mconf/bbb-webrtc-sfu/blob/master/config/default.example.yml), at the end of file (easier for diff visualization).
2. Clearly explain the purpose of the new parameter, followed by the default value, the allowed values and the type of the value (Number, String, etc.). This explanation is currently being added in the [example config file](https://github.com/mconf/bbb-webrtc-sfu/blob/master/config/default.example.yml) (right before the new configuration parameter), but in the future this should be added to a doc page.
