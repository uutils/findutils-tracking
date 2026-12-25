# Various tracking tools for findutils

[![CI](https://github.com/uutils/findutils-tracking/actions/workflows/gnu-data.yml/badge.svg)](https://github.com/uutils/findutils-tracking/actions/workflows/gnu-data.yml)

Tracking the evolution of https://github.com/uutils/findutils

## GNU testsuite comparison

Below is the evolution of how many GNU tests uutils/findutils passes.

![GNU testsuite evolution](gnu-results.svg)

Refreshed twice a day by github actions. Changes are documented in the json file ([gnu-result.json](gnu-result.json)).

## BFS testsuite comparison

Below is the evolution of how many [BFS](https://github.com/tavianator/bfs) tests uutils/findutils passes.

![BFS testsuite evolution](bfs-results.svg)

Changes are documented in the json file ([bfs-result.json](bfs-result.json)).

Remaining failures are tracked in https://github.com/uutils/findutils/issues/1160.

The graphs are drawn by the code shared with the other uutils tracking repositories, see [uutils-tracking](https://github.com/uutils/uutils-tracking).

Compares only the Linux execution.

Based on:
* https://github.com/uutils/findutils/blob/main/util/build-gnu.sh
* https://github.com/uutils/findutils/blob/main/util/build-bfs.sh
