多线程下载类库，搞了几
天才完成...1. 
1. 1. 1. 
1. 1. 
1. 
使用方法:
`  helper.StopEvent += helper_StopEvent;
            helper.DownloadEvent += helper_DownloadEvent;
            helper.ErrorMakedEvent += helper_ErrorMakedEvent;
            FYJ.Download.DownloadInfo info = new FYJ.Download.DownloadInfo();
            info.ThreadCount = (int)this.numericUpDown1.Value;
            info.IsOver = true;
            info.DownLoadUrl = this.textBox1.Text;
            info.LocalSaveFolder = "e:\\";
            helper.StartDownload(info);`