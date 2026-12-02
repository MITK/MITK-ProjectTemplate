# The Qt part of the example segmentation tool: its GUI. Auto-loaded together
# with MitkSegmentationUI, so it is there whenever the Segmentation views show
# tool GUIs. Keeping it out of MitkExampleModule matters: that module is loaded
# at every application start (see autoload/IO), also by command-line apps
# without any GUI, and must therefore not depend on Qt widgets.
mitk_create_module(ExampleModuleSegmentationUI
  DEPENDS PRIVATE MitkSegmentationUI
  AUTOLOAD_WITH MitkSegmentationUI
)
