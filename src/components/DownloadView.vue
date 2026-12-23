<template>
  <div class="flex-1 flex overflow-hidden">
    <!-- Left Panel -->
    <section class="w-[65%] flex flex-col bg-surface relative">
      <div class="flex-1 overflow-y-auto px-8 py-6">
        <div class="max-w-xl mx-auto w-full flex flex-col gap-6">
          <!-- Title -->
          <div class="flex flex-col gap-1">
            <h1 class="font-headline text-2xl font-bold leading-tight text-on-surface">全平台视频下载VIDEO</h1>
            <p class="text-on-surface-variant text-sm">输入链接即刻解析高清数字资产</p>
          </div>
          
          <!-- URL Input -->
          <div class="flex flex-col gap-3">
            <div class="relative">
              <textarea 
                ref="urlInput"
                v-model="url"
                aria-label="Paste video URL here" 
                class="w-full h-24 bg-surface-container-highest rounded-md p-3 text-on-surface placeholder:text-outline-variant resize-none font-body text-sm border-2 border-transparent focus:border-primary focus:outline-none transition-all"
                placeholder="在此处粘贴需要解析的视频链接..."
                @contextmenu.prevent="showContextMenu"
              />
              <!-- Context Menu -->
              <div 
                v-if="contextMenuVisible" 
                class="absolute z-50 bg-surface-container-high rounded-lg shadow-lg border border-outline-variant/20 py-1 min-w-[120px]"
                :style="{ top: contextMenuY + 'px', left: contextMenuX + 'px' }"
              >
                <button 
                  class="w-full px-4 py-2 text-left text-sm text-on-surface hover:bg-surface-container-highest transition-colors flex items-center gap-2"
                  @click="handleContextMenuAction('cut')"
                >
                  <MaterialIcon name="content_cut" :size="16" />
                  <span>剪切</span>
                </button>
                <button 
                  class="w-full px-4 py-2 text-left text-sm text-on-surface hover:bg-surface-container-highest transition-colors flex items-center gap-2"
                  @click="handleContextMenuAction('copy')"
                >
                  <MaterialIcon name="content_copy" :size="16" />
                  <span>复制</span>
                </button>
                <button 
                  class="w-full px-4 py-2 text-left text-sm text-on-surface hover:bg-surface-container-highest transition-colors flex items-center gap-2"
                  @click="handleContextMenuAction('paste')"
                >
                  <MaterialIcon name="content_paste" :size="16" />
                  <span>粘贴</span>
                </button>
                <div class="h-px bg-outline-variant/20 my-1"></div>
                <button 
                  class="w-full px-4 py-2 text-left text-sm text-on-surface hover:bg-surface-container-highest transition-colors flex items-center gap-2"
                  @click="handleContextMenuAction('delete')"
                >
                  <MaterialIcon name="delete" :size="16" />
                  <span>删除</span>
                </button>
                <button 
                  class="w-full px-4 py-2 text-left text-sm text-on-surface hover:bg-surface-container-highest transition-colors flex items-center gap-2"
                  @click="handleContextMenuAction('selectAll')"
                >
                  <MaterialIcon name="select_all" :size="16" />
                  <span>全选</span>
                </button>
              </div>
            </div>
            <!-- 解析模式选择（暂隐藏，保留代码；改为 true 即可恢复） -->
            <div v-if="SHOW_PARSE_MODE" class="flex items-center gap-1.5">
              <span class="text-[11px] text-on-surface-variant">解析模式：</span>
              <button
                v-for="m in parseModes"
                :key="m.value"
                class="px-2.5 py-1 text-[11px] font-semibold rounded-full border transition-colors"
                :class="parseMode === m.value
                  ? 'bg-primary-container text-on-primary-container border-primary/40'
                  : 'bg-surface-container-lowest text-on-surface-variant border-outline-variant/20 hover:border-primary/40'"
                :disabled="isParsing"
                :title="m.tip"
                @click="parseMode = m.value"
              >
                {{ m.label }}
              </button>
            </div>
            <div class="flex gap-3">
              <button
                class="flex-1 flex items-center justify-center gap-2 rounded-md h-10 bg-surface-container-highest text-on-surface font-headline font-semibold text-sm hover:bg-surface-variant transition-colors border border-outline-variant/10"
                @click="pasteUrl"
              >
                <MaterialIcon name="content_paste" :size="18" />
                <span>粘贴链接</span>
              </button>
              <button
                class="flex-[1.5] flex items-center justify-center gap-2 rounded-md h-10 font-headline font-semibold text-sm transition-all border-2 bg-tertiary-container/40 text-tertiary border-tertiary/30 hover:bg-tertiary-container/60 hover:border-tertiary/50 disabled:opacity-50 disabled:cursor-not-allowed"
                :disabled="isParsing"
                @click="parseVideo"
              >
                <MaterialIcon v-if="isParsing" name="sync" :size="18" class="animate-spin" />
                <MaterialIcon v-else name="bolt" :size="18" />
                <span>{{ isParsing ? '解析中...' : '解析视频信息' }}</span>
              </button>
            </div>
          </div>
          
          <!-- YouTube Cookie Hint -->
          <div v-if="isYouTubeUrl && !hasParsed" class="flex flex-col gap-2 p-4 bg-tertiary-container/30 rounded-lg border border-tertiary/20">
            <div class="flex items-start gap-3">
              <MaterialIcon name="info" :size="20" class="text-tertiary flex-shrink-0 mt-0.5" />
              <div class="flex-1">
                <p class="text-sm font-medium text-on-surface">YouTube 视频需要 Cookie 才能下载</p>
                <p class="text-xs text-on-surface-variant mt-1 leading-relaxed">
                  由于 YouTube 的限制，需安装 Chrome 插件
                  <span class="font-medium text-tertiary">Get cookies.txt LOCALLY</span>
                  导出 cookies 文件命名为 cookies.txt，然后在设置中导入并且需要经常更新cookies.txt。
                </p>
                <button 
                  @click="openCookieHelp"
                  class="mt-2 text-xs text-tertiary hover:text-tertiary/80 underline underline-offset-2 transition-colors"
                >
                  查看详细教程
                </button>
              </div>
            </div>
          </div>

          <!-- Bilibili Cookie Hint -->
          <div v-if="showBilibiliCookieHint && !hasParsed" class="flex flex-col gap-2 p-4 bg-tertiary-container/30 rounded-lg border border-tertiary/20">
            <div class="flex items-start gap-3">
              <MaterialIcon name="info" :size="20" class="text-tertiary flex-shrink-0 mt-0.5" />
              <div class="flex-1">
                <p class="text-sm font-medium text-on-surface">B站视频需要 Cookie 才能下载</p>
                <p class="text-xs text-on-surface-variant mt-1 leading-relaxed">
                  由于 B站的限制，需要导入 cookies.txt 文件才能下载完整视频。
                </p>
                <button 
                  @click="goToSettings"
                  class="mt-2 flex items-center gap-1 text-xs text-tertiary hover:text-tertiary/80 underline underline-offset-2 transition-colors"
                >
                  <MaterialIcon name="settings" :size="14" />
                  <span>去设置导入 Cookie</span>
                </button>
              </div>
            </div>
          </div>

          <!-- Supported Platforms -->
          <div class="flex flex-col gap-2 mt-2">
            <span class="text-[10px] font-bold text-outline uppercase tracking-[0.1em] ml-1">支持解析平台</span>
            <div class="flex items-center gap-4 px-4 py-2.5 bg-surface-container-low rounded-lg border border-outline-variant/10">
              <div v-for="platform in platforms" :key="platform.name" class="flex items-center gap-2 transition-all cursor-default">
                <MaterialIcon :name="platform.icon" :size="18" class="text-primary" :weight="200"/>
                <span class="text-[11px] font-medium text-on-surface-variant">{{ platform.name }}</span>
              </div>
            </div>
          </div>
          
          <!-- Batch Download Panel (抖音主页枚举) -->
          <div v-if="batchResult" class="mt-2 flex flex-col gap-3">
            <div class="flex items-center justify-between border-b border-outline-variant/20 pb-2">
              <h3 class="font-headline text-sm font-bold text-on-surface">
                批量下载 - {{ batchResult.title }}（共 {{ batchResult.batchVideos?.length || 0 }} 个）
              </h3>
              <div class="flex items-center gap-2">
                <button
                  class="px-2 py-1 text-[11px] font-semibold rounded-md bg-surface-container-highest text-on-surface hover:bg-surface-variant transition-colors"
                  @click="toggleBatchSelectAll"
                >
                  {{ batchAllSelected ? '取消全选' : '全选' }}
                </button>
                <button
                  class="p-1 text-on-surface-variant hover:text-error transition-colors"
                  @click="clearBatchResult"
                  title="关闭批量面板"
                >
                  <MaterialIcon name="close" :size="16" />
                </button>
              </div>
            </div>

            <!-- 登录墙提示：未登录只能看第一页 -->
            <div v-if="batchResult.loginWall" class="flex items-start gap-2 p-3 bg-amber-container/30 rounded-md border border-amber/30">
              <MaterialIcon name="info" :size="16" class="text-amber flex-shrink-0 mt-0.5" />
              <div class="flex-1">
                <p class="text-xs text-on-surface leading-relaxed">
                  <template v-if="batchResult.cookieInfo?.error">
                    未登录状态抖音只开放第一页作品
                    <template v-if="batchResult.totalWorks">（已获取 {{ batchResult.batchVideos?.length || 0 }} / {{ batchResult.totalWorks }} 个）</template>。
                    检测到 cookie 未生效：{{ batchResult.cookieInfo.error }}。
                  </template>
                  <template v-else>
                    抖音返回了登录限制
                    <template v-if="batchResult.totalWorks">（已获取 {{ batchResult.batchVideos?.length || 0 }} / {{ batchResult.totalWorks }} 个）</template>。
                    cookie 已成功写入且包含 sessionid，通常不是 cookie 失效，而是短时间访问过频触发的临时风控——等 1~2 分钟再解析一次往往就正常了。
                  </template>
                </p>
                <p class="text-[11px] text-on-surface-variant mt-1 leading-relaxed">
                  cookie 状态：{{ describeCookieInfo(batchResult.cookieInfo) }}
                </p>
                <p class="text-xs text-on-surface leading-relaxed mt-1">
                  <template v-if="batchResult.cookieInfo?.error">用 Get cookies.txt 插件在已登录的抖音网页导出 cookies，到设置中导入后重新解析，即可获取全部作品。</template>
                  <template v-else>若反复出现，请重新导出一次 cookie 再导入（旧 cookie 可能已被抖音标记）。</template>
                  <button
                    class="ml-1 text-amber underline underline-offset-2 hover:text-amber/80 transition-colors"
                    @click="goToSettings"
                  >去设置导入</button>
                </p>
              </div>
            </div>

            <!-- 列表来源切换：作品 / 喜欢 / 收藏 + 排序（多链接解析无此维度，隐藏） -->
            <div v-if="!batchResult.isMulti" class="flex items-center gap-2 flex-wrap">
              <span class="text-[11px] text-on-surface-variant">列表来源：</span>
              <button
                v-for="tab in batchTabs"
                :key="tab.value"
                class="px-3 py-1 text-[11px] font-semibold rounded-full border transition-colors"
                :class="activeBatchTab === tab.value
                  ? 'bg-primary-container text-on-primary-container border-primary/40'
                  : 'bg-surface-container-lowest text-on-surface-variant border-outline-variant/20 hover:border-primary/40'"
                :disabled="isParsing"
                @click="switchBatchTab(tab.value)"
              >
                {{ tab.label }}
              </button>
              <span class="text-[11px] text-on-surface-variant ml-auto">排序：</span>
              <button
                class="px-2.5 py-1 text-[11px] font-semibold rounded-full border transition-colors"
                :class="batchSortMode === 'hot'
                  ? 'bg-primary-container text-on-primary-container border-primary/40'
                  : 'bg-surface-container-lowest text-on-surface-variant border-outline-variant/20 hover:border-primary/40'"
                @click="setBatchSort('hot')"
              >
                热度
              </button>
              <button
                class="px-2.5 py-1 text-[11px] font-semibold rounded-full border transition-colors"
                :class="batchSortMode === 'time'
                  ? 'bg-primary-container text-on-primary-container border-primary/40'
                  : 'bg-surface-container-lowest text-on-surface-variant border-outline-variant/20 hover:border-primary/40'"
                @click="setBatchSort('time')"
              >
                时间
              </button>
            </div>

            <div class="flex items-center justify-between gap-2 flex-wrap">
              <div class="flex items-center gap-1.5">
                <span class="text-[11px] font-mono text-on-surface-variant">已选 {{ selectedBatchIds.size }} 个</span>
                <span class="text-[11px] text-on-surface-variant ml-1">勾选前</span>
                <input
                  v-model="batchSelectCount"
                  type="text"
                  inputmode="numeric"
                  placeholder="全部"
                  class="w-14 px-1.5 py-0.5 text-[11px] font-mono rounded border border-outline-variant/30 bg-surface-container-lowest text-on-surface outline-none focus:border-primary/50"
                  @input="applyBatchSelectCount"
                />
                <span class="text-[11px] text-on-surface-variant">个</span>
              </div>
              <button
                class="flex items-center gap-2 px-4 py-2 rounded-md h-9 font-headline font-semibold text-sm transition-all border-2 bg-tertiary-container/40 text-tertiary border-tertiary/30 hover:bg-tertiary-container/60 hover:border-tertiary/50 disabled:opacity-50 disabled:cursor-not-allowed"
                :disabled="selectedBatchIds.size === 0 || isBatchDownloading || isParsing"
                @click="startBatchDownload"
              >
                <MaterialIcon v-if="isBatchDownloading" name="sync" :size="16" class="animate-spin" />
                <MaterialIcon v-else name="download" :size="16" />
                <span>{{ isBatchDownloading ? '批量下载中...' : '下载选中视频' }}</span>
              </button>
            </div>

            <div class="flex flex-col gap-1 max-h-96 overflow-y-auto pr-1">
              <label
                v-for="item in visibleBatchVideos"
                :key="item.id"
                class="flex items-center gap-3 p-2 rounded-md cursor-pointer transition-colors border"
                :class="selectedBatchIds.has(item.id) ? 'bg-surface-container-highest/50 border-primary/30' : 'bg-surface-container-lowest border-outline-variant/20 hover:border-primary/40'"
                @click="toggleBatchItem(item.id)"
              >
                <div
                  class="size-4 rounded-sm border-2 flex-shrink-0"
                  :class="selectedBatchIds.has(item.id) ? 'border-primary bg-primary' : 'border-outline-variant bg-surface'"
                />
                <div
                  class="w-16 h-10 rounded-sm bg-surface-variant bg-cover bg-center flex-shrink-0"
                  :style="{ backgroundImage: `url(${item.cover})` }"
                />
                <span class="text-xs text-on-surface line-clamp-1 flex-1">{{ item.title }}</span>
                <span v-if="item.qualityLabel" class="text-[10px] font-mono font-bold text-tertiary bg-tertiary-container/40 px-1 rounded-sm flex-shrink-0" :title="`下载清晰度 ${item.qualityLabel}`">
                  {{ item.qualityLabel }}
                </span>
                <span v-if="item.diggCount" class="text-[10px] font-mono text-primary flex-shrink-0 flex items-center gap-0.5" :title="`点赞 ${item.diggCount}`">
                  <MaterialIcon name="favorite" :size="11" />{{ formatCount(item.diggCount) }}
                </span>
                <span v-if="item.collectCount" class="text-[10px] font-mono text-tertiary flex-shrink-0" :title="`收藏 ${item.collectCount}`">
                  {{ formatCount(item.collectCount) }}★
                </span>
                <span v-if="item.duration" class="text-[10px] font-mono text-on-surface-variant flex-shrink-0">
                  {{ formatDuration(item.duration) }}
                </span>
              </label>
            </div>

            <!-- 大列表分批渲染：避免一次渲染上千条封面导致内存爆掉 -->
            <div v-if="hasMoreBatchVideos" class="flex justify-center">
              <button
                class="text-[11px] text-primary border border-primary/30 rounded-md px-3 py-1.5 hover:bg-primary-container/30 transition-colors"
                @click="batchRenderLimit += BATCH_RENDER_STEP"
              >
                加载更多（已显示 {{ visibleBatchVideos.length }} / {{ batchResult.batchVideos?.length }}）
              </button>
            </div>
          </div>

          <!-- Preview Section -->
          <div v-if="videoInfo" class="mt-2 flex flex-col gap-4">
            <h3 class="font-headline text-sm font-bold text-on-surface border-b border-outline-variant/20 pb-2">解析结果预览</h3>
            
            <!-- Video Info Card -->
            <div class="flex gap-4 p-3 bg-surface-container-low rounded-md border border-outline-variant/10">
              <div 
                class="w-40 h-24 rounded-sm bg-surface-variant bg-cover bg-center flex-shrink-0 relative overflow-hidden shadow-sm"
                :style="{ backgroundImage: `url(${videoInfo.thumbnail})` }"
              >
                <div v-if="videoInfo.duration" class="absolute bottom-1 right-1 bg-inverse-surface/80 backdrop-blur-sm text-inverse-on-surface text-[10px] font-mono px-1 rounded-sm">
                  {{ formatDuration(videoInfo.duration) }}
                </div>
              </div>
              <div class="flex flex-col flex-1 justify-between py-0.5">
                <div>
                  <h4 class="font-headline text-sm font-bold text-on-surface leading-snug line-clamp-2">{{ videoInfo.title }}</h4>
                  <p v-if="videoInfo.uploader" class="text-xs text-on-surface-variant mt-1 flex items-center gap-1">
                    <MaterialIcon name="account_circle" :size="14" />
                    <span>{{ videoInfo.uploader }}</span>
                  </p>
                </div>
                <div class="flex items-center gap-3 text-[11px] text-on-surface-variant font-mono">
                  <span v-if="videoInfo.duration" class="flex items-center gap-1">
                    <MaterialIcon name="schedule" :size="14" />
                    {{ formatDuration(videoInfo.duration) }}
                  </span>
                  <span v-if="selectedFormat?.filesize" class="flex items-center gap-1">
                    <MaterialIcon name="database" :size="14" />
                    {{ formatFileSize(selectedFormat.filesize) }}
                  </span>
                </div>
              </div>
            </div>
            
            <!-- Format Selection - Two Column Layout -->
            <div class="flex flex-col gap-2">
              <span class="text-[11px] font-bold text-outline uppercase tracking-wider">视频格式 (MP4) - 共 {{ videoInfo.formats?.length || 0 }} 个</span>
              <div class="grid grid-cols-2 gap-2">
                <label 
                  v-for="format in videoInfo.formats" 
                  :key="format.formatId"
                  class="flex items-center justify-between p-2.5 rounded-md cursor-pointer transition-colors"
                  :class="selectedFormat?.formatId === format.formatId ? 'bg-surface-container-highest/50 border border-primary/30 hover:bg-primary-container/20' : 'bg-surface-container-lowest border border-outline-variant/20 hover:border-primary/40'"
                  @click="selectVideoFormat(format)"
                >
                  <div class="flex items-center gap-2">
                    <div 
                      class="size-4 rounded-full border-4 flex-shrink-0"
                      :class="selectedFormat?.formatId === format.formatId ? 'border-primary bg-surface' : 'border-outline-variant bg-surface'"
                    />
                    <span class="text-xs font-semibold" :class="selectedFormat?.formatId === format.formatId ? 'text-on-surface' : 'text-on-surface font-medium'">{{ format.quality }}</span>
                  </div>
                  <span class="text-[10px] font-mono text-on-surface-variant">{{ format.filesize ? formatFileSize(format.filesize) : '未知大小' }}</span>
                </label>
              </div>
            </div>
            
            <!-- YouTube Audio Formats -->
            <div v-if="videoInfo.isYoutube === true && videoInfo.audioFormats?.length" class="flex flex-col gap-2">
              <span class="text-[11px] font-bold text-outline uppercase tracking-wider">纯音频格式 - 共 {{ videoInfo.audioFormats.length }} 个</span>
              <div class="grid grid-cols-2 gap-2">
                <label 
                  v-for="format in videoInfo.audioFormats" 
                  :key="format.formatId"
                  class="flex items-center justify-between p-2.5 rounded-md cursor-pointer transition-colors"
                  :class="selectedAudioFormat?.formatId === format.formatId ? 'bg-surface-container-highest/50 border border-primary/30 hover:bg-primary-container/20' : 'bg-surface-container-lowest border border-outline-variant/20 hover:border-primary/40'"
                  @click="selectAudioFormat(format)"
                >
                  <div class="flex items-center gap-2">
                    <div 
                      class="size-4 rounded-full border-4 flex-shrink-0"
                      :class="selectedAudioFormat?.formatId === format.formatId ? 'border-primary bg-surface' : 'border-outline-variant bg-surface'"
                    />
                    <span class="text-xs font-semibold" :class="selectedAudioFormat?.formatId === format.formatId ? 'text-on-surface' : 'text-on-surface font-medium'">{{ format.quality }}</span>
                  </div>
                  <span class="text-[10px] font-mono text-on-surface-variant">{{ format.filesize ? formatFileSize(format.filesize) : '未知大小' }}</span>
                </label>
              </div>
            </div>
            
            <!-- YouTube Audio Tracks -->
            <div v-if="videoInfo.isYoutube === true && videoInfo.audioTracks?.length" class="flex flex-col gap-2">
              <span class="text-[11px] font-bold text-outline uppercase tracking-wider">音频轨道 - 共 {{ videoInfo.audioTracks.length }} 个</span>
              <div class="grid grid-cols-2 gap-2">
                <label 
                  v-for="track in videoInfo.audioTracks" 
                  :key="track.id"
                  class="flex items-center justify-between p-2.5 rounded-md cursor-pointer transition-colors"
                  :class="selectedAudioTrack?.id === track.id ? 'bg-surface-container-highest/50 border border-primary/30 hover:bg-primary-container/20' : 'bg-surface-container-lowest border border-outline-variant/20 hover:border-primary/40'"
                  @click="selectAudioTrack(track)"
                >
                  <div class="flex items-center gap-2">
                    <div 
                      class="size-4 rounded-full border-4 flex-shrink-0"
                      :class="selectedAudioTrack?.id === track.id ? 'border-primary bg-surface' : 'border-outline-variant bg-surface'"
                    />
                    <span class="text-xs font-semibold" :class="selectedAudioTrack?.id === track.id ? 'text-on-surface' : 'text-on-surface font-medium'">{{ track.name }}</span>
                  </div>
                  <span class="text-[10px] font-mono text-on-surface-variant">{{ track.language }}</span>
                </label>
              </div>
            </div>
            
            <!-- YouTube Subtitles -->
            <div v-if="videoInfo.isYoutube === true && videoInfo.subtitles?.length" class="flex flex-col gap-2">
              <span class="text-[11px] font-bold text-outline uppercase tracking-wider">字幕 - 共 {{ videoInfo.subtitles.length }} 个</span>
              <div class="flex flex-wrap gap-2">
                <label 
                  v-for="sub in videoInfo.subtitles" 
                  :key="sub.language"
                  class="flex items-center gap-2 px-3 py-2 rounded-md cursor-pointer transition-colors"
                  :class="selectedSubtitles.includes(sub.language) ? 'bg-surface-container-highest/50 border border-primary/30 hover:bg-primary-container/20' : 'bg-surface-container-lowest border border-outline-variant/20 hover:border-primary/40'"
                  @click="selectSubtitle(sub.language)"
                >
                  <div 
                    class="size-3 rounded-sm border-2 flex-shrink-0"
                    :class="selectedSubtitles.includes(sub.language) ? 'border-primary bg-primary' : 'border-outline-variant bg-surface'"
                  />
                  <span class="text-xs font-semibold" :class="selectedSubtitles.includes(sub.language) ? 'text-on-surface' : 'text-on-surface font-medium'">{{ sub.name }}</span>
                </label>
              </div>
            </div>
            
            <!-- Download Button -->
            <button 
              class="w-full flex items-center justify-center gap-2 rounded-xl h-12 font-headline font-bold text-base shadow-md hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300 mt-4 text-on-primary-fixed gradient-btn-orange"
              :disabled="(!selectedFormat && !selectedAudioFormat && selectedSubtitles.length === 0) || isDownloading"
              @click="startDownload"
            >
              <MaterialIcon v-if="isDownloading" name="sync" :size="24" class="animate-spin" />
              <MaterialIcon v-else name="download" :size="24" />
              <span>{{ isDownloading ? '正在下载...' : (downloadMode === 'audio' ? '下载纯音频' : (downloadMode === 'subtitle' ? '下载字幕' : '立即下载所选资源')) }}</span>
            </button>
          </div>
        </div>
      </div>
      
      <!-- Progress Bar -->
      <div 
        v-if="isParsing"
        class="sticky bottom-0 left-0 w-full bg-surface-container-low/95 backdrop-blur-md border-t border-outline-variant/15 px-8 py-3.5 z-20 shadow-sticky-up"
      >
        <div class="max-w-xl mx-auto flex flex-col gap-2">
          <div class="flex justify-between items-center text-[12px] font-semibold">
            <div class="flex items-center gap-2 text-primary">
              <MaterialIcon name="sync" :size="16" class="animate-spin" />
              <span class="tracking-wide">{{ parseProgressText }}</span>
            </div>
            <div class="flex items-center gap-2">
              <span class="font-mono text-primary font-bold">{{ parseProgress }}%</span>
              <button
                v-if="multiParsing"
                class="px-2 py-0.5 text-[11px] font-semibold rounded-full border border-error/40 text-error bg-error-container/20 hover:bg-error-container/40 transition-colors disabled:opacity-50"
                :disabled="multiCancelRequested"
                @click="cancelMultiParse"
              >
                {{ multiCancelRequested ? '停止中' : '停止' }}
              </button>
            </div>
          </div>
          <div class="h-1.5 w-full bg-surface-container-highest rounded-full overflow-hidden">
            <div 
              class="h-full bg-[#FFB347] rounded-full transition-all duration-500 shadow-[0_0_8px_rgba(255,179,71,0.4)]"
              :style="{ width: parseProgress + '%' }"
            />
          </div>
        </div>
      </div>
    </section>
    
    <!-- Right Panel - Task Queue -->
    <section class="w-[45%] bg-surface-container-low flex flex-col pt-6 px-6 pb-6 shadow-ambient z-10 border-l border-outline-variant/10">
      <div class="flex items-center justify-between mb-3">
        <h2 class="font-headline text-base font-bold text-on-surface">任务队列</h2>
        <div class="flex items-center gap-2">
          <span class="text-[10px] font-mono font-bold text-on-secondary-container bg-secondary-container px-1.5 py-0.5 rounded-sm">
            {{ activeTaskCount }} 进行中
          </span>
          <button
            class="p-1.5 text-on-surface-variant hover:text-on-surface rounded-sm hover:bg-surface-container-highest transition-colors"
            @click="clearCompletedTasks"
            title="清除已完成任务"
          >
            <MaterialIcon name="clear_all" :size="18" />
          </button>
          <button
            class="flex items-center gap-1 px-2 py-1.5 text-[10px] font-semibold text-on-surface-variant hover:text-primary rounded-sm hover:bg-surface-container-highest transition-colors"
            :disabled="isCleaningTemp"
            @click="cleanupTempFiles"
            title="清理下载残留的临时分片文件"
          >
            <MaterialIcon v-if="isCleaningTemp" name="sync" :size="14" class="animate-spin" />
            <MaterialIcon v-else name="delete_sweep" :size="14" />
            <span>清理垃圾</span>
          </button>
        </div>
      </div>

      <!-- 过滤与失败重试工具条 -->
      <div class="flex items-center gap-2 mb-3 flex-wrap">
        <button
          class="px-2.5 py-1 text-[11px] font-semibold rounded-full border transition-colors"
          :class="taskFilter === 'all'
            ? 'bg-primary-container text-on-primary-container border-primary/40'
            : 'bg-surface-container-lowest text-on-surface-variant border-outline-variant/20 hover:border-primary/40'"
          @click="taskFilter = 'all'"
        >
          全部 {{ downloadTasks.length }}
        </button>
        <button
          class="px-2.5 py-1 text-[11px] font-semibold rounded-full border transition-colors"
          :class="taskFilter === 'error'
            ? 'bg-error-container text-on-error-container border-error/40'
            : 'bg-surface-container-lowest text-on-surface-variant border-outline-variant/20 hover:border-error/40'"
          @click="taskFilter = 'error'"
        >
          失败 {{ failedTaskCount }}
        </button>
        <template v-if="taskFilter === 'error' && failedTaskCount > 0">
          <button
            class="px-2.5 py-1 text-[11px] font-semibold rounded-full border border-outline-variant/30 bg-surface-container-lowest text-on-surface-variant hover:border-primary/40 transition-colors"
            @click="toggleSelectAllFailed"
          >
            {{ allFailedSelected ? '取消全选' : '全选失败' }}
          </button>
          <button
            class="flex items-center gap-1 px-3 py-1 text-[11px] font-semibold rounded-full border-2 bg-tertiary-container/40 text-tertiary border-tertiary/30 hover:bg-tertiary-container/60 hover:border-tertiary/50 disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
            :disabled="selectedTaskIds.size === 0 || isRetrying"
            @click="retrySelectedTasks"
          >
            <MaterialIcon v-if="isRetrying" name="sync" :size="13" class="animate-spin" />
            <MaterialIcon v-else name="refresh" :size="13" />
            <span>{{ isRetrying ? '重试中...' : `重试选中 (${selectedTaskIds.size})` }}</span>
          </button>
        </template>
      </div>

      <!-- Task List -->
      <div class="flex flex-col gap-3 overflow-y-auto pr-1 pb-4">
        <div v-if="filteredTasks.length === 0" class="flex flex-col items-center justify-center py-12 text-on-surface-variant">
          <MaterialIcon name="download_for_offline" :size="48" class="mb-3 opacity-30" />
          <p class="text-sm">{{ taskFilter === 'error' ? '没有失败任务' : '暂无下载任务' }}</p>
          <p class="text-xs mt-1 opacity-70">{{ taskFilter === 'error' ? '所有任务都下载成功了 🎉' : '解析视频后点击下载按钮添加任务' }}</p>
        </div>

        <div
          v-for="task in filteredTasks"
          :key="task.id"
          class="flex flex-col p-3 rounded-md border transition-all"
          :class="{
            'bg-surface-container-lowest shadow-sm border-outline-variant/10': task.status === 'downloading' || task.status === 'merging',
            'bg-surface-container-lowest border-outline-variant/10 opacity-70': task.status === 'pending',
            'bg-surface-container-highest/60 border-outline-variant/5': task.status === 'completed',
            'bg-error-container/10 border-error/20': task.status === 'error',
            'bg-amber-container/20 border-amber/30': task.status === 'paused'
          }"
        >
          <div class="flex gap-3">
            <!-- 失败任务勾选框 -->
            <div
              v-if="task.status === 'error'"
              class="size-4 mt-1 rounded-sm border-2 flex-shrink-0 cursor-pointer transition-colors"
              :class="selectedTaskIds.has(task.id) ? 'border-primary bg-primary' : 'border-outline-variant bg-surface hover:border-primary/50'"
              @click="toggleTaskSelect(task.id)"
            />
            <!-- Thumbnail -->
            <div
              class="w-20 h-14 rounded-sm bg-surface-variant bg-cover bg-center flex-shrink-0 relative overflow-hidden"
              :style="{ backgroundImage: `url(${task.videoInfo.thumbnail})` }"
            >
              <div v-if="task.videoInfo.duration" class="absolute bottom-1 right-1 bg-inverse-surface/80 text-inverse-on-surface text-[8px] font-mono px-0.5 rounded-sm">
                {{ formatDuration(task.videoInfo.duration) }}
              </div>
              <div v-if="task.status === 'pending'" class="absolute inset-0 bg-surface/40 flex items-center justify-center backdrop-blur-[1px]">
                <MaterialIcon name="hourglass_empty" class="text-on-surface" :size="18" />
              </div>
            </div>
            
            <!-- Task Info -->
            <div class="flex flex-col flex-1 justify-between min-w-0 py-0.5">
              <div class="flex justify-between items-start gap-2">
                <h4 
                  class="font-headline text-xs font-bold truncate"
                  :class="task.status === 'pending' ? 'text-on-surface opacity-70' : 'text-on-surface'"
                >
                  {{ task.videoInfo.title }}
                </h4>
                <button 
                  class="text-on-surface-variant hover:text-error transition-colors flex-shrink-0"
                  @click="removeTask(task.id)"
                >
                  <MaterialIcon name="close" :size="14" />
                </button>
              </div>
              
              <!-- Downloading/Merging Status -->
              <template v-if="task.status === 'downloading' || task.status === 'merging'">
                <div class="flex items-center justify-between text-[10px] text-on-surface-variant font-mono">
                  <span>
                    <span v-if="task.status === 'merging'" class="text-primary">{{ task.statusMessage || '正在合并音视频...' }}</span>
                    <span v-else-if="task.speed">{{ task.speed }} - ETA {{ task.eta }}</span>
                    <span v-else>正在下载...</span>
                  </span>
                  <div class="flex items-center gap-2">
                    <button
                      class="text-on-surface-variant hover:text-amber transition-colors"
                      @click="pauseTask(task.id)"
                      title="暂停下载"
                    >
                      <MaterialIcon name="pause" :size="14" />
                    </button>
                    <span class="font-bold text-primary">{{ Math.round(task.progress || 0) }}%</span>
                  </div>
                </div>
                <div class="h-1.5 w-full bg-surface-container-highest rounded-full overflow-hidden mt-1">
                  <div 
                    class="h-full bg-primary-fixed rounded-full transition-all duration-300"
                    :class="{ 'animate-pulse': task.status === 'merging' }"
                    :style="{ width: (task.progress || 0) + '%' }"
                  />
                </div>
              </template>
              
              <!-- Paused Status -->
              <template v-else-if="task.status === 'paused'">
                <div class="flex items-center justify-between text-[10px] text-on-surface-variant font-mono">
                  <span class="text-amber">已暂停</span>
                  <div class="flex items-center gap-2">
                    <button
                      class="text-on-surface-variant hover:text-primary transition-colors"
                      @click="resumeTask(task)"
                      title="继续下载"
                    >
                      <MaterialIcon name="play_arrow" :size="14" />
                    </button>
                    <span class="font-bold text-amber">{{ Math.round(task.progress || 0) }}%</span>
                  </div>
                </div>
                <div class="h-1.5 w-full bg-surface-container-highest rounded-full overflow-hidden mt-1">
                  <div 
                    class="h-full bg-amber rounded-full transition-all duration-300"
                    :style="{ width: (task.progress || 0) + '%' }"
                  />
                </div>
              </template>
              
              <!-- Pending Status -->
              <div v-else-if="task.status === 'pending'" class="flex items-center gap-1.5 text-[10px] text-on-surface-variant mt-1.5">
                <MaterialIcon name="pending" :size="12" />
                <span>等待下载...</span>
              </div>
              
              <!-- Completed Status -->
              <div v-else-if="task.status === 'completed'" class="flex items-center justify-between mt-1">
                <span class="text-[10px] text-on-surface-variant font-mono">{{ task.selectedFormat.quality }}</span>
                <button 
                  class="p-1 text-on-surface-variant hover:text-primary transition-colors"
                  @click="openFileLocation(task)"
                >
                  <MaterialIcon name="folder_open" :size="16" />
                </button>
              </div>
              
              <!-- Error Status -->
              <div v-else-if="task.status === 'error'" class="flex items-center gap-1.5 text-[10px] text-error mt-1.5">
                <MaterialIcon name="error" :size="12" />
                <span class="truncate">{{ task.error || '下载失败' }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Storage Info -->
      <div class="mt-auto pt-4 border-t border-outline-variant/10 flex items-center justify-between text-[11px] text-on-surface-variant">
        <div class="flex items-center gap-2">
          <MaterialIcon name="storage" :size="14" />
          <span>存储空间: {{ storageInfo }}</span>
        </div>
        <div class="flex items-center gap-2">
          <span class="font-mono">{{ downloadDir }}</span>
          <button 
            class="p-1 hover:bg-surface-container-highest rounded transition-colors"
            @click="selectDownloadDir"
          >
            <MaterialIcon name="folder_open" :size="14" />
          </button>
        </div>
      </div>
    </section>

    <!-- 多链接解析失败弹窗：展示全部失败链接，支持单条/全部复制 -->
    <Teleport to="body">
      <div
        v-if="failedLinksVisible"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/50 p-4"
        @click.self="closeFailedLinks"
      >
        <div class="w-full max-w-lg max-h-[80vh] flex flex-col bg-surface-container-high rounded-xl shadow-2xl border border-outline-variant/30">
          <!-- 头部 -->
          <div class="flex items-start gap-2 px-4 py-3 border-b border-outline-variant/20">
            <MaterialIcon name="error_outline" :size="18" class="text-error flex-shrink-0 mt-0.5" />
            <div class="flex-1 min-w-0">
              <h3 class="text-sm font-semibold text-on-surface">解析失败的链接（{{ failedLinks.length }} 条）</h3>
              <p class="text-[11px] text-on-surface-variant mt-0.5 leading-relaxed">{{ failedLinksNote }}</p>
            </div>
            <button
              class="p-1 rounded hover:bg-surface-container-highest text-on-surface-variant transition-colors"
              title="关闭"
              @click="closeFailedLinks"
            >
              <MaterialIcon name="close" :size="16" />
            </button>
          </div>

          <!-- 失败链接列表（全部展示） -->
          <div class="flex-1 overflow-y-auto px-2 py-2">
            <div
              v-for="(item, idx) in failedLinks"
              :key="item.link + '-' + idx"
              class="flex items-start gap-2 px-2 py-1.5 rounded-md hover:bg-surface-container-highest/60"
            >
              <span class="w-6 flex-shrink-0 text-right text-[11px] font-mono text-on-surface-variant mt-0.5">{{ idx + 1 }}</span>
              <div class="flex-1 min-w-0">
                <p class="text-xs text-on-surface break-all select-text leading-relaxed">{{ item.link }}</p>
                <p v-if="item.reason" class="text-[10px] text-error/80 mt-0.5 break-all leading-relaxed">{{ item.reason }}</p>
              </div>
              <button
                class="flex-shrink-0 p-1 rounded hover:bg-surface-container-highest transition-colors"
                :class="copiedFailedLink === item.link ? 'text-primary' : 'text-on-surface-variant hover:text-primary'"
                :title="copiedFailedLink === item.link ? '已复制' : '复制此链接'"
                @click="copyOneFailedLink(item.link)"
              >
                <MaterialIcon :name="copiedFailedLink === item.link ? 'check' : 'content_copy'" :size="14" />
              </button>
            </div>
          </div>

          <!-- 底部操作 -->
          <div class="flex items-center justify-end gap-2 px-4 py-3 border-t border-outline-variant/20">
            <button
              class="px-3 py-1.5 text-xs rounded-md border border-outline-variant/30 text-on-surface-variant hover:bg-surface-container-highest transition-colors"
              @click="closeFailedLinks"
            >
              关闭
            </button>
            <button
              class="flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold rounded-md bg-primary text-on-primary hover:bg-primary/90 transition-colors"
              @click="copyAllFailedLinks"
            >
              <MaterialIcon :name="failedLinksCopied ? 'check' : 'content_copy'" :size="14" />
              <span>{{ failedLinksCopied ? '已复制' : `复制全部（${failedLinks.length} 条）` }}</span>
            </button>
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import MaterialIcon from './icons/MaterialIcon.vue'
import type { VideoInfo, VideoFormat, DownloadTask, AudioFormat, AudioTrack, BatchVideo } from '../types'

// URL Input
const url = ref('')

// 检测是否为 YouTube 链接
const hasParsed = ref(false)
const isYouTubeUrl = computed(() => {
  const urlStr = url.value.trim().toLowerCase()
  return urlStr.includes('youtube.com') || urlStr.includes('youtu.be')
})

// 检测是否为 B站 链接（用于显示 Cookie 提示）
const showBilibiliCookieHint = computed(() => {
  const urlStr = url.value.trim().toLowerCase()
  return urlStr.includes('bilibili.com') || urlStr.includes('b23.tv')
})

// 跳转到设置页
function goToSettings() {
  window.dispatchEvent(new CustomEvent('navigate-to-settings'))
}

// 打开 Cookie 帮助页面
function openCookieHelp() {
  window.electronAPI?.shell?.openExternal?.('https://github.com/cshuangyy/videdown/wiki/YouTube-Cookie-Setup')
}
const isParsing = ref(false)
// 解析模式入口开关：默认关闭（隐藏 UI），解析仍固定使用 auto 自动识别
const SHOW_PARSE_MODE = false
// 解析模式：auto 自动识别 / single 强制单视频 / batch 强制主页批量
const parseMode = ref<'auto' | 'single' | 'batch'>('auto')
const parseModes: Array<{ label: string; value: 'auto' | 'single' | 'batch'; tip: string }> = [
  { label: '自动', value: 'auto', tip: '根据链接自动识别单视频或主页' },
  { label: '单视频', value: 'single', tip: '强制按单个视频解析' },
  { label: '主页批量', value: 'batch', tip: '强制按博主主页批量枚举' },
]
const parseProgress = ref(0)
// 解析进度文案（多链接解析时显示 i/N）
const parseProgressText = ref('正在提取视频元数据...')
// 多链接一次最多解析条数（链接再多也只取前 100 条）
const MULTI_LINK_LIMIT = 100
// 单条链接解析超时（毫秒）：超时即跳过，避免个别链接把整批卡死
// 单条超时需大于主进程最坏耗时（分享页探测 <=8s + CDP 预算 42s + 启动开销），
// 否则会出现"前端已判失败、主进程还在跑"的孤儿解析，下一批又叠一层浏览器导致风控加剧
const MULTI_ITEM_TIMEOUT = 60000
// 逐条解析之间的间隔（毫秒）：放慢节奏，减少被限流的概率
const MULTI_ITEM_GAP = 200
// 多链接解析进行中标记（用于显示"停止"按钮）
const multiParsing = ref(false)
const multiCancelRequested = ref(false)

function sleep(ms: number) {
  return new Promise<void>(resolve => setTimeout(resolve, ms))
}

// 给单条解析加超时保护：超时抛错，由调用方计为失败并继续下一条
function withTimeout<T>(p: Promise<T>, ms: number): Promise<T> {
  return Promise.race([
    p,
    new Promise<T>((_, reject) => setTimeout(() => reject(new Error('解析超时')), ms)),
  ])
}

// 停止多链接解析（已解析出的结果保留）
function cancelMultiParse() {
  if (!multiParsing.value) return
  multiCancelRequested.value = true
  parseProgressText.value = '正在停止...'
}

// ---------- 多链接解析失败弹窗 ----------
const failedLinksVisible = ref(false)
const failedLinksNote = ref('')
const failedLinks = ref<Array<{ link: string; reason: string }>>([])
const failedLinksCopied = ref(false)
const copiedFailedLink = ref('')
let failedLinksCopiedTimer: ReturnType<typeof setTimeout> | null = null

function openFailedLinks(note: string, failures: Array<{ link: string; reason: string }>) {
  failedLinksNote.value = note
  failedLinks.value = [...failures]
  failedLinksCopied.value = false
  copiedFailedLink.value = ''
  failedLinksVisible.value = true
}

function closeFailedLinks() {
  failedLinksVisible.value = false
}

async function writeClipboard(text: string): Promise<boolean> {
  try {
    if (window.electronAPI?.clipboard?.writeText) {
      await window.electronAPI.clipboard.writeText(text)
    } else {
      await navigator.clipboard.writeText(text)
    }
    return true
  } catch (e: any) {
    console.log('[multi] 复制失败:', e?.message || e)
    return false
  }
}

// 复制全部失败链接（每行一条）
async function copyAllFailedLinks() {
  if (failedLinks.value.length === 0) return
  const ok = await writeClipboard(failedLinks.value.map(f => f.link).join('\n'))
  if (!ok) return
  failedLinksCopied.value = true
  if (failedLinksCopiedTimer) clearTimeout(failedLinksCopiedTimer)
  failedLinksCopiedTimer = setTimeout(() => { failedLinksCopied.value = false }, 1800)
}

// 复制单条失败链接
async function copyOneFailedLink(link: string) {
  const ok = await writeClipboard(link)
  if (!ok) return
  copiedFailedLink.value = link
  if (failedLinksCopiedTimer) clearTimeout(failedLinksCopiedTimer)
  failedLinksCopiedTimer = setTimeout(() => { copiedFailedLink.value = '' }, 1800)
}
const videoInfo = ref<VideoInfo | null>(null)
// 批量下载状态（抖音主页枚举）
const batchResult = ref<VideoInfo | null>(null)
const selectedBatchIds = ref<Set<string>>(new Set())
// 列表渲染窗口：主页枚举可能一次拿到 1600+ 条，全部渲染（每条都带远程封面图）
// 会把渲染进程内存吃满导致闪退，这里默认只渲染前 200 条，其余"加载更多"分批展示
const BATCH_RENDER_STEP = 200
const batchRenderLimit = ref(BATCH_RENDER_STEP)
const visibleBatchVideos = computed(() =>
  (batchResult.value?.batchVideos || []).slice(0, batchRenderLimit.value)
)
const hasMoreBatchVideos = computed(() =>
  (batchResult.value?.batchVideos?.length || 0) > batchRenderLimit.value
)
const batchAllSelected = computed(() => {
  const list = batchResult.value?.batchVideos || []
  return list.length > 0 && selectedBatchIds.value.size === list.length
})
const isBatchDownloading = ref(false)
const batchTabs = [
  { label: '作品', value: 'post' },
  { label: '喜欢', value: 'like' },
  { label: '收藏', value: 'favorite_collection' },
]
const activeBatchTab = computed(() => batchResult.value?.batchTab || 'post')
const batchSortMode = ref<'hot' | 'time'>('hot')
// 勾选前 N 个的输入（空 = 保持默认全选）
const batchSelectCount = ref('')

// 按"勾选前 N 个"输入更新选中集合：空输入恢复全选，超出总数自动截断
function applyBatchSelectCount() {
  const list = batchResult.value?.batchVideos
  if (!list || list.length === 0) return
  const raw = batchSelectCount.value.trim()
  if (!raw) {
    selectedBatchIds.value = new Set(list.map(v => v.id))
    return
  }
  let n = parseInt(raw, 10)
  if (isNaN(n) || n < 1) {
    n = 1
    batchSelectCount.value = '1'
  }
  if (n > list.length) {
    n = list.length
    batchSelectCount.value = String(n)
  }
  selectedBatchIds.value = new Set(list.slice(0, n).map(v => v.id))
}

// 批量列表排序：热度（点赞→收藏）或时间（最新在前）
function setBatchSort(mode: 'hot' | 'time') {
  batchSortMode.value = mode
  const list = batchResult.value?.batchVideos
  if (!list) return
  if (mode === 'hot') {
    list.sort((a, b) => {
      const ad = a.diggCount || 0
      const bd = b.diggCount || 0
      if (ad !== bd) return bd - ad
      return (b.collectCount || 0) - (a.collectCount || 0)
    })
  } else {
    list.sort((a, b) => (b.createTime || 0) - (a.createTime || 0))
  }
  // 排序后重新应用"勾选前 N 个"（若已输入）
  if (batchSelectCount.value.trim()) applyBatchSelectCount()
}

// cookie 状态文案：让"配了 cookie 仍被提示登录"的情况一眼可查
function describeCookieInfo(info?: VideoInfo['cookieInfo']) {
  if (!info) return '未知（未收到 cookie 信息）'
  if (!info.configured) return '未配置 cookie 文件'
  if (info.applied === 0) return info.error || 'cookie 未写入浏览器'
  if (!info.hasSession) return `已写入 ${info.applied} 条，但缺少 sessionid（导出时可能未登录）`
  return `已写入 ${info.applied} 条抖音 cookie（含 sessionid）`
}

// 数字缩写：12051 -> 1.2万
function formatCount(n: number): string {
  if (n >= 10000) return (n / 10000).toFixed(1).replace(/\.0$/, '') + '万'
  return String(n)
}

// 切换批量列表来源：修改主页 URL 的 showTab 参数后重新解析
function switchBatchTab(tab: string) {
  if (activeBatchTab.value === tab || isParsing.value) return
  const base = batchResult.value?.webpageUrl || url.value
  if (!base || !base.includes('douyin.com/user/')) return
  try {
    const u = new URL(base)
    if (tab === 'post') {
      u.searchParams.delete('showTab')
      u.searchParams.delete('showSubTab')
    } else {
      u.searchParams.set('showTab', tab)
    }
    url.value = u.toString()
    batchResult.value = null
    selectedBatchIds.value = new Set()
    parseVideo()
  } catch (e) {
    // URL 构建失败则忽略
  }
}
const selectedFormat = ref<VideoFormat | null>(null)
const selectedAudioFormat = ref<AudioFormat | null>(null)
const selectedAudioTrack = ref<AudioTrack | null>(null)
const selectedSubtitles = ref<string[]>([])
const downloadMode = ref<'video' | 'audio' | 'subtitle'>('video')
const isDownloading = ref(false)
const urlInput = ref<HTMLTextAreaElement | null>(null)

// 选择视频格式（互斥：取消音频格式和字幕选择，保留音频轨道）
function selectVideoFormat(format: VideoFormat) {
  selectedFormat.value = format
  downloadMode.value = 'video'
  // 取消音频格式选择
  selectedAudioFormat.value = null
  // 取消字幕选择
  selectedSubtitles.value = []
}

// 选择音频格式（互斥：取消视频格式、音频轨道和字幕选择）
function selectAudioFormat(format: AudioFormat) {
  selectedAudioFormat.value = format
  downloadMode.value = 'audio'
  // 取消视频格式选择
  selectedFormat.value = null
  // 取消音频轨道
  selectedAudioTrack.value = null
  // 取消字幕选择
  selectedSubtitles.value = []
}

// 选择音频轨道（辅助选项，不取消视频格式，但取消纯音频和字幕）
function selectAudioTrack(track: AudioTrack) {
  selectedAudioTrack.value = track
  // 取消纯音频格式和字幕
  selectedAudioFormat.value = null
  selectedSubtitles.value = []
  // 如果没有选视频格式，自动选第一个
  if (!selectedFormat.value && videoInfo.value?.formats?.length) {
    selectedFormat.value = videoInfo.value.formats[0]
  }
  downloadMode.value = 'video'
}

// 选择字幕（互斥：取消视频和音频选择）
function selectSubtitle(language: string) {
  const index = selectedSubtitles.value.indexOf(language)
  if (index > -1) {
    selectedSubtitles.value.splice(index, 1)
  } else {
    selectedSubtitles.value = [language] // 只保留当前选中的字幕
  }
  // 取消视频和音频选择
  selectedFormat.value = null
  selectedAudioFormat.value = null
  selectedAudioTrack.value = null
  downloadMode.value = 'subtitle'
}

// Context Menu
const contextMenuVisible = ref(false)
const contextMenuX = ref(0)
const contextMenuY = ref(0)

function showContextMenu(event: MouseEvent) {
  contextMenuX.value = event.offsetX
  contextMenuY.value = event.offsetY
  contextMenuVisible.value = true
}

function hideContextMenu() {
  contextMenuVisible.value = false
}

async function handleContextMenuAction(action: string) {
  const input = urlInput.value
  if (!input) return

  const start = input.selectionStart || 0
  const end = input.selectionEnd || 0
  const selectedText = url.value.substring(start, end)

  switch (action) {
    case 'cut':
      if (selectedText) {
        await window.electronAPI?.clipboard?.writeText?.(selectedText)
        url.value = url.value.substring(0, start) + url.value.substring(end)
        input.setSelectionRange(start, start)
      }
      break
    case 'copy':
      if (selectedText) {
        await window.electronAPI?.clipboard?.writeText?.(selectedText)
      }
      break
    case 'paste':
      try {
        const text = await window.electronAPI?.clipboard?.readText?.()
        if (text) {
          url.value = url.value.substring(0, start) + text + url.value.substring(end)
          const newPos = start + text.length
          input.setSelectionRange(newPos, newPos)
        }
      } catch (e) {
        console.error('Failed to paste:', e)
      }
      break
    case 'delete':
      if (selectedText) {
        url.value = url.value.substring(0, start) + url.value.substring(end)
        input.setSelectionRange(start, start)
      }
      break
    case 'selectAll':
      input.select()
      break
  }
  hideContextMenu()
}

// Click outside to close context menu
onMounted(() => {
  document.addEventListener('click', hideContextMenu)
  // 全局只订阅一次下载进度，按 taskId 分发给对应任务
  if (!stopProgressListener) {
    stopProgressListener = window.electronAPI.onDownloadProgress(dispatchDownloadProgress)
  }
})

onUnmounted(() => {
  document.removeEventListener('click', hideContextMenu)
  stopProgressListener?.()
  stopProgressListener = null
  if (failedLinksCopiedTimer) {
    clearTimeout(failedLinksCopiedTimer)
    failedLinksCopiedTimer = null
  }
})

// Download Tasks
const downloadTasks = ref<DownloadTask[]>([])
const downloadDir = ref('')
// 任务队列过滤与失败重试
const taskFilter = ref<'all' | 'error'>('all')
const selectedTaskIds = ref<Set<string>>(new Set())
const isRetrying = ref(false)
const isCleaningTemp = ref(false)

// 队列清理：已完成任务最多只留最近 20 条记录，防止任务积压导致界面卡顿
// 注意：下载中/等待中/暂停/失败的任务一律保留，只裁剪"已成功"的历史记录
const MAX_COMPLETED_TASKS = 20
function pruneCompletedTasks() {
  const completed = downloadTasks.value.filter(t => t.status === 'completed')
  if (completed.length <= MAX_COMPLETED_TASKS) return
  // 列表最新在前，末尾即最早完成的，从末尾裁掉
  const removeIds = new Set(completed.slice(MAX_COMPLETED_TASKS).map(t => t.id))
  downloadTasks.value = downloadTasks.value.filter(t => !removeIds.has(t.id))
  if (selectedTaskIds.value.size > 0) {
    const next = new Set(selectedTaskIds.value)
    for (const id of removeIds) next.delete(id)
    selectedTaskIds.value = next
  }
}
function pushTask(task: DownloadTask) {
  downloadTasks.value.unshift(task)
  pruneCompletedTasks()
}

// 清理非法文件名字符
function sanitizeFilename(filename: string): string {
  // 替换 Windows 和 Unix 中的非法字符 + 控制字符（换行/制表符等，Windows 不允许），并压缩空白
  return filename
    .replace(/[<>"/\\|?*]/g, '_')
    .replace(/[\x00-\x1F\x7F]/g, ' ')
    .replace(/\s+/g, ' ')
    .trim()
}

// Platforms
const platforms = [
  { name: '抖音', icon: 'music_note' },
  { name: '小红书', icon: 'menu_book' },
  { name: 'B站', icon: 'live_tv' },
  { name: 'YouTube', icon: 'smart_display' },
  { name: 'Instagram', icon: 'photo_camera' },
]

// Computed
const activeTaskCount = computed(() => {
  return downloadTasks.value.filter(t => t.status === 'downloading' || t.status === 'pending' || t.status === 'merging' || t.status === 'paused').length
})

const failedTaskCount = computed(() => {
  return downloadTasks.value.filter(t => t.status === 'error').length
})

const filteredTasks = computed(() => {
  if (taskFilter.value === 'error') {
    return downloadTasks.value.filter(t => t.status === 'error')
  }
  return downloadTasks.value
})

const storageInfo = computed(() => {
  return '可用'
})

// Methods
function formatDuration(seconds?: number): string {
  if (!seconds) return ''
  const mins = Math.floor(seconds / 60)
  const secs = Math.floor(seconds % 60)
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

function formatFileSize(bytes?: number): string {
  if (bytes === undefined || bytes === null) return '未知'
  if (bytes === 0) return '大小未知'
  const mb = bytes / 1024 / 1024
  if (mb < 1024) {
    return `${mb.toFixed(1)} MB`
  }
  return `${(mb / 1024).toFixed(2)} GB`
}

async function pasteUrl() {
  try {
    const text = await window.electronAPI.clipboard.readText()
    url.value = text
  } catch (e) {
    console.error('Failed to read clipboard:', e)
  }
}

// 从分享文本中提取有效链接
function extractUrl(text: string): string {
  // 移除乱码字符（锟斤拷等）
  const cleanText = text.replace(/锟斤拷|锟|斤|拷/g, '').trim()
  
  // 抖音链接匹配
  const douyinMatch = cleanText.match(/https:\/\/v\.douyin\.com\/[a-zA-Z0-9_\-]+/i)
  if (douyinMatch) return douyinMatch[0]
  
  // 小红书链接匹配
  const xiaohongshuMatch = cleanText.match(/https:\/\/www\.xiaohongshu\.com\/discovery\/item\/[a-zA-Z0-9]+[^\s`]*/i)
  if (xiaohongshuMatch) return xiaohongshuMatch[0]
  
  // B站链接匹配
  const bilibiliMatch = cleanText.match(/https:\/\/www\.bilibili\.com\/video\/[a-zA-Z0-9]+[^\s`]*/i)
  if (bilibiliMatch) return bilibiliMatch[0]
  
  // B站短链接
  const b23Match = cleanText.match(/https:\/\/b23\.tv\/[a-zA-Z0-9]+/i)
  if (b23Match) return b23Match[0]
  
  // YouTube链接匹配
  const youtubeMatch = cleanText.match(/https:\/\/(www\.)?(youtube\.com\/watch\?v=[a-zA-Z0-9_-]+|youtu\.be\/[a-zA-Z0-9_-]+)/i)
  if (youtubeMatch) return 'https://' + (youtubeMatch[1] || '') + youtubeMatch[2]
  
  // Instagram链接匹配
  const instagramMatch = cleanText.match(/https:\/\/(www\.)?instagram\.com\/[^\s]+/i)
  if (instagramMatch) return instagramMatch[0]
  
  // 如果没有匹配到特定平台，尝试提取任何URL
  const generalMatch = cleanText.match(/https?:\/\/[^\s\u4e00-\u9fa5]+/i)
  if (generalMatch) return generalMatch[0]
  
  return cleanText
}

// 从粘贴文本中提取全部抖音单视频链接（保序去重，过滤主页链接）
// 仅用于"多条单视频链接"场景；单链接与主页批量仍走原逻辑
function extractUrls(text: string): string[] {
  const cleanText = (text || '').replace(/锟斤拷|锟|斤|拷/g, '')
  // 抖音单视频：短链 v.douyin.com/xxx、视频页 /video/ID、图文 /note/ID、图集 /slides/ID
  const re = /https?:\/\/(?:v\.douyin\.com\/[A-Za-z0-9_\-]+|(?:www\.|m\.)?douyin\.com\/(?:video|note|slides)\/\d+[^\s<>"'，。]*)/gi
  const seen = new Set<string>()
  const out: string[] = []
  for (const m of cleanText.matchAll(re)) {
    const link = m[0].replace(/[.,;:)\]}>"'，。]+$/, '')
    // 主页链接交给主页批量逻辑，这里跳过
    if (/douyin\.com\/(?:share\/)?user\//.test(link)) continue
    if (seen.has(link)) continue
    seen.add(link)
    out.push(link)
  }
  return out
}

// 多链接解析：逐条走单视频解析（'single'），结果聚合到批量面板（边解析边出列表）
async function parseMultiVideos(links: string[]) {
  const total = links.length
  const limited = links.slice(0, MULTI_LINK_LIMIT)
  if (total > MULTI_LINK_LIMIT) {
    alert(`一次最多解析 ${MULTI_LINK_LIMIT} 个视频，已自动取前 ${MULTI_LINK_LIMIT} 条链接`)
  }

  isParsing.value = true
  multiParsing.value = true
  multiCancelRequested.value = false
  parseProgress.value = 0
  parseProgressText.value = `正在解析 1/${limited.length} 条链接...`
  videoInfo.value = null
  selectedFormat.value = null
  selectedBatchIds.value = new Set()
  batchRenderLimit.value = BATCH_RENDER_STEP

  const settings = JSON.parse(localStorage.getItem('settings') || '{}')
  const cookiesFile = settings.cookiesFile || ''

  const seenIds = new Set<string>()
  // 失败记录：保留链接 + 原因，最后统一在弹窗里全部展示并支持复制
  const failures: Array<{ link: string; reason: string }> = []

  // 先把面板立起来（空列表），每解析成功一条就追加，避免长时间白屏以为卡死
  batchResult.value = {
    id: 'multi',
    title: '多链接解析',
    thumbnail: '',
    webpageUrl: '',
    formats: [],
    isBatch: true,
    isMulti: true,
    batchVideos: [],
  } as VideoInfo

  try {
    for (let i = 0; i < limited.length; i++) {
      // 用户中途点"停止"
      if (multiCancelRequested.value) {
        console.log('[multi] 用户停止解析，已完成', i, '/', limited.length)
        break
      }

      parseProgressText.value = `正在解析 ${i + 1}/${limited.length} 条链接（已完成 ${i} 条）...`
      parseProgress.value = Math.round((i / limited.length) * 100)

      try {
        // 单条限时：避免某条链接让解析流程卡死，超时即跳过
        const info = await withTimeout(
          window.electronAPI.ytdlp.parse(limited[i], cookiesFile, 'single'),
          MULTI_ITEM_TIMEOUT,
        )
        const id = info?.id ? String(info.id) : ''
        if (!id) {
          failures.push({ link: limited[i], reason: '未解析到视频信息' })
        } else if (seenIds.has(id)) {
          // 同一视频的不同短链去重
        } else {
          seenIds.add(id)
          const fmt = info.formats?.[0]
          const item: BatchVideo = {
            id,
            title: info.title || '抖音视频',
            cover: info.thumbnail || '',
            duration: info.duration || 0,
            url: info.webpageUrl || limited[i],
            directUrl: fmt?.url,
            qualityLabel: fmt?.quality,
          }
          // 追加到面板列表，并默认勾选
          batchResult.value?.batchVideos?.push(item)
          selectedBatchIds.value = new Set([...selectedBatchIds.value, id])
        }
      } catch (e: any) {
        console.log('[multi] 解析失败:', limited[i], e?.message || e)
        // 去掉 IPC 外层包装（Error invoking remote method 'ytdlp:parse': Error: ...），只留真实原因
        const raw = String(e?.message || e || '解析失败')
          .replace(/^Error invoking remote method '[^']+':\s*(Error:\s*)?/, '')
          .trim()
        failures.push({
          link: limited[i],
          reason: raw.length > 80 ? raw.slice(0, 80) + '…' : raw,
        })
      }

      // 成功条数进度 + 少量间隔，避免短时间内高频打接口
      parseProgress.value = Math.round(((i + 1) / limited.length) * 100)
      if (i < limited.length - 1) await sleep(MULTI_ITEM_GAP)
    }

    const parsedCount = batchResult.value?.batchVideos?.length || 0

    if (parsedCount === 0) {
      batchResult.value = null
      if (failures.length > 0) {
        openFailedLinks('未能从这些链接中解析出视频，失败链接如下', failures)
      } else {
        alert('解析失败：未能从这些链接中解析出视频')
      }
      return
    }

    batchSelectCount.value = ''
    videoInfo.value = null
    parseProgress.value = 100

    if (failures.length > 0) {
      // 全部失败链接展示在弹窗里，支持一键复制
      openFailedLinks(`已成功解析 ${parsedCount} 个视频，以下 ${failures.length} 条链接解析失败`, failures)
    }
  } finally {
    isParsing.value = false
    multiParsing.value = false
    multiCancelRequested.value = false
    parseProgressText.value = '正在提取视频元数据...'
  }
}

async function parseVideo() {
  if (!url.value || isParsing.value) return

  // 标记已点击解析按钮，隐藏 YouTube 提示
  hasParsed.value = true

  // 多链接（多个抖音单视频链接）：走批量解析分支，不影响单链接/主页批量逻辑
  const multiLinks = extractUrls(url.value)
  if (multiLinks.length >= 2) {
    // 输入框规范化为"每行一个链接"，避免原始聊天文本干扰再次解析
    url.value = multiLinks.join('\n')
    await parseMultiVideos(multiLinks)
    return
  }

  // 提取有效链接
  const extractedUrl = extractUrl(url.value)
  if (extractedUrl !== url.value) {
    url.value = extractedUrl
  }
  
  isParsing.value = true
  parseProgress.value = 0
  videoInfo.value = null
  selectedFormat.value = null
  
  // Simulate progress
  const progressInterval = setInterval(() => {
    if (parseProgress.value < 90) {
      parseProgress.value += Math.random() * 15
    }
  }, 200)
  
  try {
    // 获取 cookies 文件路径
    const settings = JSON.parse(localStorage.getItem('settings') || '{}')
    const cookiesFile = settings.cookiesFile || ''
    
    const info = await window.electronAPI.ytdlp.parse(url.value, cookiesFile, parseMode.value)
    videoInfo.value = info

    // 抖音主页枚举结果：进入批量下载面板
    if (info.isBatch && info.batchVideos && info.batchVideos.length > 0) {
      batchResult.value = info
      batchRenderLimit.value = BATCH_RENDER_STEP
      selectedBatchIds.value = new Set(info.batchVideos.map((v: BatchVideo) => v.id))
      batchSelectCount.value = ''
      videoInfo.value = null
      parseProgress.value = 100
      return
    }
    batchResult.value = null
    selectedBatchIds.value = new Set()
    
    // B站预览图需要特殊处理（添加referer）
    if (isBilibiliUrl(url.value) && info.thumbnail) {
      fetchBilibiliThumbnail(info.thumbnail)
    }
    
    // Auto select best quality
    if (info.formats && info.formats.length > 0) {
      selectedFormat.value = info.formats[0]
      downloadMode.value = 'video'
    } else if (info.audioFormats && info.audioFormats.length > 0) {
      // 如果没有视频格式但有音频格式，自动选择音频模式
      selectedAudioFormat.value = info.audioFormats[0]
      downloadMode.value = 'audio'
    }
    
    // Auto select original language audio track (default/first track)
    if (info.audioTracks && info.audioTracks.length > 0) {
      // 优先选择默认轨道或第一个轨道（通常是原语言）
      const defaultTrack = info.audioTracks.find((t: AudioTrack) => t.name?.toLowerCase().includes('default') || t.language === 'original')
      selectedAudioTrack.value = defaultTrack || info.audioTracks[0]
    } else {
      selectedAudioTrack.value = null
    }
    parseProgress.value = 100
  } catch (e: any) {
    let errorMsg = e.message || '未知错误'
    
    // 优化错误提示
    if (errorMsg.includes('未获取到作品列表') || errorMsg.includes('未枚举到视频')) {
      // 主页枚举失败：原样展示主进程给出的诊断（cookie 条数 / 是否含 sessionid / 风控提示）
      // 不能再被下面的 "登录" 规则改写成"该视频需要登录才能访问"
    } else if (errorMsg.includes('not a valid URL') || errorMsg.includes('Unsupported URL') || errorMsg.includes('url')) {
      errorMsg = '请输入有效的链接'
    } else if (errorMsg.includes('not found') || errorMsg.includes('404')) {
      errorMsg = '视频不存在或已被删除'
    } else if (errorMsg.includes('private') || errorMsg.includes('登录')) {
      errorMsg = '该视频需要登录才能访问'
    } else if (errorMsg.includes('network') || errorMsg.includes('timeout')) {
      errorMsg = '网络连接超时，请检查网络后重试'
    } else if (errorMsg.includes('ffmpeg') || errorMsg.includes('FFmpeg')) {
      errorMsg = 'FFmpeg 未找到，请确保 ffmpeg.exe 存在于程序目录'
    } else if (errorMsg.toLowerCase().includes('yt-dlp') && (errorMsg.includes('not found') || errorMsg.includes('未找到') || errorMsg.includes('cannot find') || errorMsg.includes('enoent'))) {
      errorMsg = 'yt-dlp 未找到，请确保 yt-dlp.exe 存在于程序目录'
    } else if (!errorMsg || errorMsg === '解析失败') {
      errorMsg = '无法解析该链接，请检查链接是否正确或尝试其他视频'
    }
    
    alert('解析失败：' + errorMsg)
  } finally {
    clearInterval(progressInterval)
    isParsing.value = false
  }
}

// 检查是否是B站链接
function isBilibiliUrl(url: string): boolean {
  return url.includes('bilibili.com') || url.includes('b23.tv')
}

// 获取B站预览图（需要referer）
async function fetchBilibiliThumbnail(thumbnailUrl: string) {
  try {
    const base64Image = await window.electronAPI.app.fetchImage(thumbnailUrl, 'https://www.bilibili.com/')
    if (base64Image && videoInfo.value) {
      videoInfo.value.thumbnail = base64Image
    }
  } catch (e) {
    console.error('Failed to fetch bilibili thumbnail:', e)
  }
}

async function startDownload() {
  if (!videoInfo.value || isDownloading.value) return
  if (downloadMode.value === 'video' && !selectedFormat.value) return
  if (downloadMode.value === 'audio' && !selectedAudioFormat.value) return
  if (downloadMode.value === 'subtitle' && selectedSubtitles.value.length === 0) return
  
  isDownloading.value = true
  
  const taskId = Date.now().toString()
  
  // 字幕下载模式
  if (downloadMode.value === 'subtitle') {
    const task: DownloadTask = {
      id: taskId,
      url: url.value,
      videoInfo: videoInfo.value,
      selectedFormat: {
        formatId: 'subtitle',
        quality: '字幕',
        ext: 'srt',
        filesize: 0
      },
      outputDir: downloadDir.value,
      status: 'pending',
      progress: 0,
      createdAt: new Date().toISOString(),
    }
    
    // 存储额外的下载选项
    ;(task as any).downloadMode = 'subtitle'
    ;(task as any).selectedSubtitles = [...selectedSubtitles.value]
    
    pushTask(task)
    
    // Start download
    processDownload(task)
    
    isDownloading.value = false
    return
  }
  
  const task: DownloadTask = {
    id: taskId,
    url: url.value,
    videoInfo: videoInfo.value,
    selectedFormat: downloadMode.value === 'audio' && selectedAudioFormat.value
      ? { ...selectedAudioFormat.value, quality: selectedAudioFormat.value.quality, ext: selectedAudioFormat.value.ext }
      : selectedFormat.value!,
    outputDir: downloadDir.value,
    status: 'pending',
    progress: 0,
    createdAt: new Date().toISOString(),
  }
  
  // 存储额外的下载选项
  ;(task as any).downloadMode = downloadMode.value
  ;(task as any).selectedAudioTrack = selectedAudioTrack.value ? { ...selectedAudioTrack.value } : null
  ;(task as any).selectedSubtitles = []
  
  pushTask(task)
  
  // Start download
  processDownload(task)
  
  isDownloading.value = false
}

// ---------- 批量下载（抖音主页枚举） ----------

function toggleBatchItem(id: string) {
  const next = new Set(selectedBatchIds.value)
  if (next.has(id)) {
    next.delete(id)
  } else {
    next.add(id)
  }
  selectedBatchIds.value = next
}

function toggleBatchSelectAll() {
  const list = batchResult.value?.batchVideos || []
  if (batchAllSelected.value) {
    selectedBatchIds.value = new Set()
  } else {
    selectedBatchIds.value = new Set(list.map(v => v.id))
  }
}

function clearBatchResult() {
  batchResult.value = null
  selectedBatchIds.value = new Set()
}

async function startBatchDownload() {
  if (!batchResult.value || isBatchDownloading.value) return
  const items = (batchResult.value.batchVideos || []).filter(v => selectedBatchIds.value.has(v.id))
  if (items.length === 0) return

  isBatchDownloading.value = true
  const settings = JSON.parse(localStorage.getItem('settings') || '{}')
  const cookiesFile = settings.cookiesFile || ''

  try {
    // 逐个处理：有直链的直接入队；没有的先解析拿最优格式
    for (const item of items) {
      let selectedFormat: VideoFormat
      let title = item.title

      if (item.directUrl) {
        selectedFormat = {
          formatId: 'direct',
          quality: item.qualityLabel || '默认',
          ext: 'mp4',
          filesize: 0,
          width: 0,
          height: 0,
          hasAudio: true,
          url: item.directUrl,
        }
      } else {
        try {
          const info = await window.electronAPI.ytdlp.parse(item.url, cookiesFile, 'single')
          if (!info || !info.formats || info.formats.length === 0) continue
          title = info.title || title
          selectedFormat = info.formats[0]
        } catch (e: any) {
          // 单个视频解析失败：加入错误任务提示
          const taskId = Date.now().toString() + Math.random().toString(36).slice(2, 6)
          const task: DownloadTask = {
            id: taskId,
            url: item.url,
            videoInfo: { id: item.id, title: item.title, thumbnail: item.cover || '', webpageUrl: item.url, formats: [] },
            selectedFormat: { formatId: 'error', quality: '解析失败', ext: 'mp4' },
            outputDir: downloadDir.value,
            status: 'error',
            progress: 0,
            error: e?.message || '解析失败',
            createdAt: new Date().toISOString(),
          }
          pushTask(task)
          continue
        }
      }

      const taskId = Date.now().toString() + Math.random().toString(36).slice(2, 6)
      const task: DownloadTask = {
        id: taskId,
        url: item.url,
        videoInfo: {
          id: item.id,
          title: title,
          thumbnail: item.cover || '',
          duration: item.duration || 0,
          webpageUrl: item.url,
          formats: [selectedFormat],
        },
        selectedFormat: selectedFormat,
        outputDir: downloadDir.value,
        status: 'pending',
        progress: 0,
        createdAt: new Date().toISOString(),
      }
      pushTask(task)
      await processDownload(task)
    }
  } finally {
    isBatchDownloading.value = false
  }
}

// 每个任务的进度处理函数（走全局单监听分发，不再给每个任务注册 IPC 监听）
const taskProgressHandlers = new Map<string, (data: any) => void>()
// 全局进度监听只注册一次：批量下载几十上百个任务时，
// 旧实现每任务一个 ipcRenderer.on，监听器线性累积且每个事件被投递 N 次，
// 渲染进程很快被拖到卡死/崩溃（这是上次"下到一半自己退出"的直接诱因）
let stopProgressListener: (() => void) | null = null

function dispatchDownloadProgress(data: any) {
  if (!data?.taskId) return
  const handler = taskProgressHandlers.get(data.taskId)
  if (handler) handler(data)
}

async function processDownload(task: DownloadTask) {
  // 找到任务在数组中的索引，确保响应式更新
  const taskIndex = downloadTasks.value.findIndex(t => t.id === task.id)
  if (taskIndex === -1) return
  
  // 如果任务已经在下载中，不要重复启动
  if (downloadTasks.value[taskIndex].status === 'downloading' || downloadTasks.value[taskIndex].status === 'merging') {
    return
  }
  
  // 更新状态为下载中
  downloadTasks.value[taskIndex].status = 'downloading'

  // 注册本任务的进度处理函数（由全局单监听分发，避免 IPC 监听器累积）
  taskProgressHandlers.set(task.id, (data: any) => {
    // 如果任务已暂停，忽略进度更新（除了完成状态）
    if (pausedTasks.has(task.id) && data.status !== 'completed') {
      return
    }

    // 通过索引更新，确保响应式
    const idx = downloadTasks.value.findIndex(t => t.id === task.id)
    if (idx !== -1) {
      if (data.status === 'merging') {
        downloadTasks.value[idx].status = 'merging'
        downloadTasks.value[idx].statusMessage = data.message || '正在合并音视频...'
        downloadTasks.value[idx].progress = 99
      } else if (data.status === 'completed') {
        downloadTasks.value[idx].status = 'completed'
        downloadTasks.value[idx].progress = 100
        pausedTasks.delete(task.id)
        // 完成即裁剪，避免已完成记录无限堆积
        pruneCompletedTasks()
      } else {
        downloadTasks.value[idx].progress = data.percent || 0
        downloadTasks.value[idx].totalSize = data.totalSize
        downloadTasks.value[idx].speed = data.speed
        downloadTasks.value[idx].eta = data.eta
      }
    }
  })

  try {
    // 检查是否有直接下载链接（抖音/快手等通过 Puppeteer 解析的平台）
    const directUrl = task.selectedFormat.url
    const isDouyin = task.url.includes('douyin.com') || task.url.includes('v.douyin.com')
    const isKuaishou = task.url.includes('kuaishou.com') || task.url.includes('v.kuaishou.com')
    const useDirectDownload = isDouyin || isKuaishou
    
    // 获取 cookies 文件路径和文件名模板
    const settings = JSON.parse(localStorage.getItem('settings') || '{}')
    const cookiesFile = settings.cookiesFile || ''
    const filenameTemplate = settings.filenameTemplate || '%(title)s'

    const downloadOptions: any = {
      url: task.url,
      formatId: task.selectedFormat.formatId,
      outputDir: task.outputDir,
      taskId: task.id,
      directUrl: useDirectDownload && directUrl ? directUrl : undefined,
      audioUrl: useDirectDownload && directUrl ? task.selectedFormat.audioUrl : undefined,
      filename: useDirectDownload && directUrl ? `${sanitizeFilename(task.videoInfo.title).slice(0, 50)}_${task.selectedFormat.quality}.mp4` : undefined,
      cookiesFile: cookiesFile,
      filenameTemplate: filenameTemplate,
    }
    
    // 添加 YouTube 特有选项
    if ((task as any).downloadMode === 'audio') {
      downloadOptions.downloadMode = 'audio'
    }
    if ((task as any).downloadMode === 'subtitle') {
      downloadOptions.downloadMode = 'subtitle'
    }
    if ((task as any).selectedAudioTrack) {
      downloadOptions.audioTrack = { ...(task as any).selectedAudioTrack }
    }
    if ((task as any).selectedSubtitles?.length > 0) {
      downloadOptions.subtitles = (task as any).selectedSubtitles
    }
    
    const result = await window.electronAPI.ytdlp.download(downloadOptions)

    // 更新任务状态到数组（确保响应式）
    const finalIdx = downloadTasks.value.findIndex(t => t.id === task.id)
    if (finalIdx !== -1) {
      downloadTasks.value[finalIdx].status = 'completed'
      downloadTasks.value[finalIdx].filePath = (result as any).filePath
      downloadTasks.value[finalIdx].progress = 100
    }
    // 完成后立即裁剪，已完成记录只保留最近 20 条
    pruneCompletedTasks()

    // Add to history
    await window.electronAPI.history.add({
      title: task.videoInfo.title,
      thumbnail: task.videoInfo.thumbnail,
      url: task.url,
      filePath: (result as any).filePath,
      format: task.selectedFormat.ext,
      quality: task.selectedFormat.quality,
    })
  } catch (e: any) {
    // 优化错误提示
    let errorMsg = e.message || '下载失败'
    
    if (errorMsg.includes('disk') || errorMsg.includes('space')) {
      errorMsg = '磁盘空间不足，请清理磁盘后重试'
    } else if (errorMsg.includes('permission') || errorMsg.includes('access')) {
      errorMsg = '没有写入权限，请更换下载目录或以管理员身份运行'
    } else if (errorMsg.includes('network') || errorMsg.includes('timeout') || errorMsg.includes('ECONNRESET')) {
      errorMsg = '网络连接中断，请检查网络后重试'
    } else if (errorMsg.includes('ffmpeg') || errorMsg.includes('FFmpeg')) {
      errorMsg = 'FFmpeg 合并失败，请确保 ffmpeg.exe 存在于程序目录'
    } else if (errorMsg.includes('cancel') || errorMsg.includes('abort')) {
      errorMsg = '下载已取消'
    } else if (errorMsg.includes('[Douyin]') || errorMsg.includes('Douyin')) {
      errorMsg = '抖音下载失败（网络波动或风控拦截），请稍后重试'
    }

    // 更新错误状态到数组（确保响应式）
    const errorIdx = downloadTasks.value.findIndex(t => t.id === task.id)
    if (errorIdx !== -1) {
      downloadTasks.value[errorIdx].status = 'error'
      downloadTasks.value[errorIdx].error = errorMsg
    }
  } finally {
    // 任务结束，注销处理函数（不再需要 IPC 侧清理）
    taskProgressHandlers.delete(task.id)
  }
}

// 存储每个任务的暂停状态
const pausedTasks = new Set<string>()

function pauseTask(taskId: string) {
  const taskIndex = downloadTasks.value.findIndex(t => t.id === taskId)
  if (taskIndex !== -1) {
    downloadTasks.value[taskIndex].status = 'paused'
    downloadTasks.value[taskIndex].speed = undefined
    downloadTasks.value[taskIndex].eta = undefined
    pausedTasks.add(taskId)
    // 通知主进程暂停下载
    window.electronAPI?.ytdlp?.pauseDownload?.(taskId)
  }
}

function resumeTask(task: DownloadTask) {
  const taskIndex = downloadTasks.value.findIndex(t => t.id === task.id)
  if (taskIndex !== -1) {
    downloadTasks.value[taskIndex].status = 'downloading'
    // 从暂停集合中移除
    pausedTasks.delete(task.id)
    // 重新启动下载
    processDownload(downloadTasks.value[taskIndex])
  }
}

function removeTask(taskId: string) {
  downloadTasks.value = downloadTasks.value.filter(t => t.id !== taskId)
  const next = new Set(selectedTaskIds.value)
  next.delete(taskId)
  selectedTaskIds.value = next
}

function clearCompletedTasks() {
  downloadTasks.value = downloadTasks.value.filter(t => t.status !== 'completed')
}

// 清理下载残留的垃圾文件（临时分片、合并残留）
async function cleanupTempFiles() {
  if (isCleaningTemp.value) return
  isCleaningTemp.value = true
  try {
    const result = await window.electronAPI.cleanupTempFiles(downloadDir.value)
    const mb = ((result?.freedBytes || 0) / 1024 / 1024).toFixed(1)
    if (result?.removed > 0) {
      alert(`已清理 ${result.removed} 个垃圾文件，释放 ${mb} MB`)
    } else {
      alert('没有发现垃圾文件，目录很干净 ✨')
    }
  } catch (e: any) {
    alert('清理失败：' + (e?.message || '未知错误'))
  } finally {
    isCleaningTemp.value = false
  }
}

// ---------- 失败任务勾选与重试 ----------

const allFailedSelected = computed(() => {
  const failed = downloadTasks.value.filter(t => t.status === 'error')
  return failed.length > 0 && failed.every(t => selectedTaskIds.value.has(t.id))
})

function toggleTaskSelect(taskId: string) {
  const next = new Set(selectedTaskIds.value)
  if (next.has(taskId)) {
    next.delete(taskId)
  } else {
    next.add(taskId)
  }
  selectedTaskIds.value = next
}

function toggleSelectAllFailed() {
  const failed = downloadTasks.value.filter(t => t.status === 'error')
  if (allFailedSelected.value) {
    selectedTaskIds.value = new Set()
  } else {
    selectedTaskIds.value = new Set(failed.map(t => t.id))
  }
}

// 重试选中的失败任务：逐个重新下载（解析失败的任务会先重新解析）
async function retrySelectedTasks() {
  const targets = downloadTasks.value.filter(t => t.status === 'error' && selectedTaskIds.value.has(t.id))
  if (targets.length === 0 || isRetrying.value) return

  isRetrying.value = true
  const settings = JSON.parse(localStorage.getItem('settings') || '{}')
  const cookiesFile = settings.cookiesFile || ''

  try {
    for (const t of targets) {
      const idx = downloadTasks.value.findIndex(x => x.id === t.id)
      if (idx === -1) continue

      // 解析失败的任务（批量里无直链的条目）：先重新解析拿格式
      if (t.selectedFormat.formatId === 'error') {
        downloadTasks.value[idx].status = 'pending'
        downloadTasks.value[idx].error = undefined
        downloadTasks.value[idx].progress = 0
        try {
          const info = await window.electronAPI.ytdlp.parse(t.url, cookiesFile, 'single')
          if (!info || !info.formats || info.formats.length === 0) {
            downloadTasks.value[idx].status = 'error'
            downloadTasks.value[idx].error = '重新解析失败'
            continue
          }
          downloadTasks.value[idx].videoInfo = { ...downloadTasks.value[idx].videoInfo, title: info.title || t.videoInfo.title, formats: info.formats }
          downloadTasks.value[idx].selectedFormat = info.formats[0]
        } catch (e: any) {
          downloadTasks.value[idx].status = 'error'
          downloadTasks.value[idx].error = e?.message || '重新解析失败'
          continue
        }
      }

      // 重置状态后重新下载
      const i2 = downloadTasks.value.findIndex(x => x.id === t.id)
      downloadTasks.value[i2].status = 'pending'
      downloadTasks.value[i2].error = undefined
      downloadTasks.value[i2].progress = 0
      downloadTasks.value[i2].speed = undefined
      downloadTasks.value[i2].eta = undefined
      await processDownload(downloadTasks.value[i2])
    }
  } finally {
    isRetrying.value = false
    selectedTaskIds.value = new Set()
  }
}

async function openFileLocation(task: DownloadTask) {
  if (task.filePath) {
    await window.electronAPI.shell.openPath(task.filePath)
  }
}

async function selectDownloadDir() {
  const dir = await window.electronAPI.dialog.selectFolder()
  if (dir) {
    downloadDir.value = dir
    // 同步保存到 settings
    const savedSettings = localStorage.getItem('settings')
    const settings = savedSettings ? JSON.parse(savedSettings) : {}
    settings.downloadDir = dir
    localStorage.setItem('settings', JSON.stringify(settings))
  }
}

// 加载下载目录
async function loadDownloadDir() {
  const savedSettings = localStorage.getItem('settings')
  if (savedSettings) {
    const settings = JSON.parse(savedSettings)
    if (settings.downloadDir) {
      downloadDir.value = settings.downloadDir
    } else {
      downloadDir.value = await window.electronAPI.app.getDefaultDownloadDir()
    }
  } else {
    downloadDir.value = await window.electronAPI.app.getDefaultDownloadDir()
  }
}

// Initialize
onMounted(async () => {
  await loadDownloadDir()
  
  // 监听标签切换事件，切换回下载页时重新加载设置
  window.addEventListener('tab-changed', async (e: any) => {
    if (e.detail === 'download') {
      await loadDownloadDir()
    }
  })
})
</script>
