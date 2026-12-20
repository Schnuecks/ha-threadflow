# The app runs the ThreadFlow image of the same version. Home Assistant hands over the options and
# the app's storage (/data) to root only, so the app runs as root inside its own container.
ARG BUILD_VERSION
FROM ghcr.io/schnuecks/threadflow:${BUILD_VERSION}
USER root
