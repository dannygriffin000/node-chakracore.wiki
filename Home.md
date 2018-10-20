Welcome to the node-chakracore wiki!{
  "os": "linux",
  "dist": "trusty",
  "sudo": false,
  "cache": "ccache",
  "group": "stable",
  "script": [
    "NODE=$(which node) make lint-ci"
  ],
  "install": [
    "NODE=$(which node) make lint-md-build"
  ],
  "node_js": "latest",
  "compiler": "clang",
  "language": "cpp",
  "before_install": [
    "export CXX=\"ccache clang++ -Qunused-arguments\"",
    "export CC=\"ccache clang -Qunused-arguments -Wno-unknown-warning-option\"",
    "export JOBS=2"
  ]
}