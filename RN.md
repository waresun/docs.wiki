JS: completeWork -> case HostComponent:createInstance -> UIManager.createView
UIManagerModule.createView -> UIImplementation.createView -> createShadowNode ; handleCreateView
createShadowNode -> ViewManager.createShadowNodeInstance -> new LayoutShadowNode
handleCreateView -> NativeViewHierarchyOptimizer.handleCreateView -> UIViewOperationQueue.enqueueCreateView