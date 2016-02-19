const string ForceDownloadOutputFileName = "defaultName.pdf";

static void ForceDownload(this HttpResponse Response, string fullPathToFile, string outputFileName = ForceDownloadOutputFileName)