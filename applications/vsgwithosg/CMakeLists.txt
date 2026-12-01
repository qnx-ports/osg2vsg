set(SOURCES
    GLMemoryExtensions.cpp
    GLSemaphore.cpp
    SharedTexture.cpp
    vsgwithosg.cpp
)

if(CMAKE_SYSTEM_NAME STREQUAL "QNX")
    set(OPENGL_LIBRARIES ${OPENGL_gles2_LIBRARY})
endif()

add_executable(vsgwithosg ${SOURCES})

target_include_directories(vsgwithosg PRIVATE ${OSG_INCLUDE_DIR})
target_link_libraries(vsgwithosg
    vsg::vsg
    osg2vsg
    ${OPENTHREADS_LIBRARIES}
    ${OSG_LIBRARIES}
    ${OSGUTIL_LIBRARIES}
    ${OSGDB_LIBRARIES}
    ${OSGGA_LIBRARIES}
    ${OSGVIEWER_LIBRARIES}
    ${OPENGL_LIBRARIES}
)
