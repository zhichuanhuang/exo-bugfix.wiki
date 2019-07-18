Samsung SM-j700F Android6.0.1 机型，(暂时只发现这个机型，其它机型没有问题)
在onVideoSizeChanged回调之前触发seek会导致打断MediaCodec的流程，无法回调MediaCodec.INFO_OUTPUT_FORMAT_CHANGED。
如果需要启播时seek到某个位置，可以在exo的prepare之前调用seek方法，
SimpleExoPlayer#prepare(MediaSource mediaSource, boolean resetPosition, boolean resetState);
resetPosition设为false。