load("@rules_cc//cc:defs.bzl", "cc_library", "cc_shared_library")

cc_library(
    name = "hello-time",
    srcs = ["hello-time.cc"],
    hdrs = ["hello-time.h"],
    visibility = ["//main:__pkg__"],
)

#bazel build //lib:hello-time-shared --experimental_cc_shared_library
cc_shared_library(
    name = "hello-time-shared",
    roots = [":hello-time"],
)
