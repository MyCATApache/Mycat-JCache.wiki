jcache启动时,会初始化一个大小是64的slabclass数组.

    
/**
	 * 内存模块初始化
	 */
	@Override
	public void slabs_init(long limit, double factor, boolean prealloc, int[] slab_sizes) {		
		
		int i = Settings.POWER_SMALLEST -1;
		int size = Settings.chunkSize+Settings.ITEM_HEADER_LENGTH;
		
		mem_limit = limit;
		
		/*
		 * 如果是预分配方式
		 */
		if(Settings.prealloc){
			/* Allocate everything in a big chunk with malloc */
			mem_base = UnSafeUtil.unsafe.allocateMemory(mem_limit);
			if(mem_base !=0){
				mem_current = mem_base;
				mem_avail = limit;
			}else{
				logger.error("Warning: Failed to allocate requested memory in  one large chunk.\nWill allocate in smaller chunks\n");
			}
		}
		
		/* 初始化 slabclass 数组, 并将内存首地址 赋值给 slabclass  */
		long scSize = Settings.MAX_NUMBER_OF_SLAB_CLASSES * SlabClassUtil.getNtotal();
		slabclass = UnSafeUtil.unsafe.allocateMemory(scSize);
		UnSafeUtil.unsafe.setMemory(slabclass, scSize, (byte)0);
		
		/* 默认 循环处理   1 - 62  号 slabclass , 0号,63号,64号 slabclass 没有初始化  */
		while(++i < Settings.MAX_NUMBER_OF_SLAB_CLASSES -1){
			if(slab_sizes!=null){
				if(slab_sizes[i-1]==0){
					break;
				}
				size = slab_sizes[i-1];
			}else if(size >= Settings.slabChunkSizeMax/factor){
				break;
			}
			
			/* Make sure items are always n-byte aligned  */
			if((size % Settings.CHUNK_ALIGN_BYTES)!=0){
				size += Settings.CHUNK_ALIGN_BYTES-(size % Settings.CHUNK_ALIGN_BYTES);
			}
			/* 指定当前 slabclass 中, 每个slab中  每个 chunk 的大小; 并指定每个slab 可以 存储 多少个 chunk */
			long slabclass = getSlabClass(i);
			SlabClassUtil.setSize(slabclass, size);
			int perslab = Settings.slabPageSize/size;
			SlabClassUtil.setPerslab(slabclass,perslab);
			/* 当前size 附加增长因子     */
			if(slab_sizes==null){
				size *=factor;
			}
			if(Settings.verbose > 1){
				logger.info("slab addr {},class {},chunk size {},perslab {}",slabclass,i,size,perslab);
			}
		}
		
		/* 指定当前最大的 slabclass 编号  */
		power_largest = i;
		/* 给最后一个 slabclass 指定   每个slab中  每个 chunk 的大小; 并指定每个slab 可以 存储 多少个 chunk */
		long largestAddr = getSlabClass(power_largest);
		SlabClassUtil.setSize(largestAddr, Settings.slabChunkSizeMax);
		SlabClassUtil.setPerslab(largestAddr, Settings.slabPageSize/Settings.slabChunkSizeMax);
		
		if(Settings.verbose > 1){
			logger.info("slab addr {}, class {},chunk size {},perslab {}",largestAddr,i,Settings.slabChunkSizeMax,Settings.slabPageSize/Settings.slabChunkSizeMax);
		}
		
		/* 如果指定预分配,则为  Settings.POWER_SMALLEST -- power_largest 的所有 slabclass,预分配一个 slab  */
		if(prealloc){
			slabs_preallocate(power_largest);
		}
	}