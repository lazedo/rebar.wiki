# REBAR_TARGET_ARCH

# REBAR_TARGET_ARCH_WORDSIZE

# REBAR_TARGET_ARCH_VSN

# REBAR_DEPS_PREFER_LIBS

A boolean environment variable. When it is set, rebar looks for all dependencies in the system-wide lib directory.
In some restricted build environments all dependencies are usually already pre-installed into a specific system-wide location, whereas internet access is prohibited which makes git clone useless.