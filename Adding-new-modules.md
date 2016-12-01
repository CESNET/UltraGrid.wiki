This info refers to current version of UltraGrid in GIT, older versions may differ.

Adding module to build system
-----------------------------

**Note:** Modular build is currently supported only for Linux, for other platforms,

Easiest way is to add module source to OBJ variable in Makefile.in. However, this variant is recommended only if module has no additional dependencies and should be linked statically with the binary, if it is not true, it is advisable to create a new target of the module.

### Naming convention

Module name is in format module_<category>_<name>.so. Names of categories can be found in file lib_common.cpp, in struct library_class_info.

### Creating target

Most commonly, you will want to add a target to ultragrid Makefile. If so, add also the target name to LIB_TARGETS variable (in configure.ac) and objects to (LIB_OBJS), its dependencies (libs) to LIB_MODULES. Variables have following semantics:

-   LIB_MODULES - list of the targets that are build if we build UltraGrid with --enable-plugins
-   LIB_OBJS - in case of static build object linked into resulting executable, with modular build unused
-   LIB_MODULES - for static build - list of libraries, not used for modular build

Creating API
------------

Individual module have different APIs, these are most commonly described in its corresponding header file (eg. capture_filter.h or video_display.h), documentation for individual APIs shoud be in corresponding header files. Resulting module has to use that API.

Registering module
------------------

Finally, when module is written, it should be registered with REGISTER_MODULE macro from lib_common.h. Eg.

`REGISTER_MODULE(blank, &capture_filter_blank, LIBRARY_CLASS_CAPTURE_FILTER, CAPTURE_FILTER_ABI_VERSION);`

Parameters are following:

- name of the module (should be the same as `<name>` of the module), not in quotation marks!
- pointer to structure defining API functions
- library class
- library specific ABI version

Example
-------

This example shows capture filter blank.

### configure.ac

Classic parameter check:

    BLANK_LIBS=
    BLANK_OBJ=
    blank=no
    define(blank_dep, libswscale)
     AC_ARG_ENABLE(blank,
    [  --disable-blank        disable blank capture filter (default is auto)]
    [                          Requires: blank_dep],
       [blank_req=$enableval],
        [blank_req=auto]
    ) 

Pkg-config check of requirements:

`PKG_CHECK_MODULES([BLANK], [blank_dep], FOUND_BLANK_DEP=yes, FOUND_BLANK_DEP=no)`

If didn't wanted the module to be explicitly disabled (req != no) and dependencies were found:

    if test $blank_req != no -a $FOUND_BLANK_DEP = yes
    then

     // Values from pkg-config
       CFLAGS="$CFLAGS ${BLANK_CFLAGS}"
       CXXFLAGS="$CXXFLAGS ${BLANK_CFLAGS}"
       BLANK_OBJ="src/capture_filter/blank.o"

     // Name of the module should respect above-mentioned naming convention. Path is somehow arbitrary:

       AC_SUBST(VCAPTURE_FILTER_BLANK_LIB_TARGET, "lib/ultragrid/module_vcapfilter_blank.so")
       LIB_TARGETS="$LIB_TARGETS $VCAPTURE_FILTER_BLANK_LIB_TARGET"
       LIB_OBJS="$LIB_OBJS $BLANK_OBJ"
       LIB_MODULES="$LIB_MODULES $BLANK_LIBS"
       blank=yes
    fi

    if test $blank_req = yes -a $blank = no; then
         AC_MSG_ERROR([Blank dep not found (libswscale)]);
    fi

We will use these values in Makefile.in furthermore

    AC_SUBST(BLANK_LIBS)
    AC_SUBST(BLANK_OBJ)

Makefile.in
-----------

There is need for one simple rule in Makefile.in:

    @VCAPTURE_FILTER_BLANK_LIB_TARGET@: @BLANK_OBJ@
       $(LINKER) $(LDFLAGS) -shared -Wl,-soname,module_vcapfilter_blank.so $^ @BLANK_LIBS@ -o $@

From the above, SONAME is not mandatory (since nothing will be linked with it) but it is a good habit do provide one.

capture_filter/blank.cpp
-------------------------

Only relevant parts of capture filter API registration.

    static const struct capture_filter_info capture_filter_blank = {
            .name = "blank",
            .init = init,
            .done = done,
            .filter = filter,
    };

    REGISTER_MODULE(blank, &capture_filter_blank, LIBRARY_CLASS_CAPTURE_FILTER, CAPTURE_FILTER_ABI_VERSION);
