# Summary
| Code | Severity | Tool | Count (5) |
|---|---|---|---|
| assertWithSideEffect | warning | cppcheck | 3 |
| qstring-allocations | warning | clazy | 2 |
# Details
| File:Line:Column | Message |
|---|---|
| <h3>assertWithSideEffect</h3> | <h4>cppcheck warning</h4> |
| [urltypes.cpp:67](https://github.com/graphia-app/graphia/blame/master/source/shared/loading/urltypes.cpp#L67 "source/shared/loading/urltypes.cpp:67"):5 | Non-pure function: &apos;std::map::contains&apos; is called inside assert statement. Assert statements are removed from release builds so the code inside assert statement is not executed. If the code is needed also in release builds, this is a bug. |
| [urltypes.cpp:74](https://github.com/graphia-app/graphia/blame/master/source/shared/loading/urltypes.cpp#L74 "source/shared/loading/urltypes.cpp:74"):5 | Non-pure function: &apos;std::map::contains&apos; is called inside assert statement. Assert statements are removed from release builds so the code inside assert statement is not executed. If the code is needed also in release builds, this is a bug. |
| [urltypes.cpp:81](https://github.com/graphia-app/graphia/blame/master/source/shared/loading/urltypes.cpp#L81 "source/shared/loading/urltypes.cpp:81"):5 | Non-pure function: &apos;std::map::contains&apos; is called inside assert statement. Assert statements are removed from release builds so the code inside assert statement is not executed. If the code is needed also in release builds, this is a bug. |
| <h3>qstring-allocations</h3> | <h4>clazy warning</h4> |
| [basegenericplugin.cpp:162](https://github.com/graphia-app/graphia/blame/master/source/shared/plugins/basegenericplugin.cpp#L162 "source/shared/plugins/basegenericplugin.cpp:162"):35 | QString(const char*) being called |
| [basegenericplugin.cpp:164](https://github.com/graphia-app/graphia/blame/master/source/shared/plugins/basegenericplugin.cpp#L164 "source/shared/plugins/basegenericplugin.cpp:164"):35 | QString(const char*) being called |
