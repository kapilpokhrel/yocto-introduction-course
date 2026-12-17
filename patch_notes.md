On uboot version `v2027.01-rc4` (commit: ddb50d58ee013903c11cb9a8f066cfe0b845b842).

OpenSSL 4.0 removed the ENGINE API. I had to patch the uboot with the following diff inspired from [this](https://mail-archive.com/u-boot%40lists.u-boot-project.org/msg13755.html)

```
diff --git a/lib/rsa/rsa-sign.c b/lib/rsa/rsa-sign.c
index 0e38c9e802f..74c2e4ba4e2 100644
--- a/lib/rsa/rsa-sign.c
+++ b/lib/rsa/rsa-sign.c
@@ -19,7 +19,14 @@
 #include <openssl/err.h>
 #include <openssl/ssl.h>
 #include <openssl/evp.h>
+
+#if OPENSSL_VERSION_NUMBER < 0x40000000L && !defined(OPENSSL_NO_ENGINE) && \
+	!defined(OPENSSL_NO_DEPRECATED_3_0)
+#define OSSL_ENGINE_SUPPORTED
 #include <openssl/engine.h>
+#else
+typedef struct engine_st ENGINE;
+#endif
 
 static int rsa_err(const char *msg)
 {
@@ -101,6 +108,7 @@ err_cert:
 static int rsa_engine_get_pub_key(const char *keydir, const char *name,
 				  ENGINE *engine, EVP_PKEY **evpp)
 {
+#ifdef OSSL_ENGINE_SUPPORTED
 	const char *engine_id;
 	char key_id[1024];
 	EVP_PKEY *key = NULL;
@@ -156,6 +164,11 @@ static int rsa_engine_get_pub_key(const char *keydir, const char *name,
 	*evpp = key;
 
 	return 0;
+#else
+	fprintf(stderr, "Built without OpenSSL engine support\n");
+
+	return -ENOTSUP;
+#endif
 }
 
 /**
@@ -230,6 +243,7 @@ static int rsa_engine_get_priv_key(const char *keydir, const char *name,
 				   const char *keyfile,
 				   ENGINE *engine, EVP_PKEY **evpp)
 {
+#ifdef OSSL_ENGINE_SUPPORTED
 	const char *engine_id;
 	char key_id[1024];
 	EVP_PKEY *key = NULL;
@@ -292,6 +306,11 @@ static int rsa_engine_get_priv_key(const char *keydir, const char *name,
 	*evpp = key;
 
 	return 0;
+#else
+	fprintf(stderr, "Built without OpenSSL engine support\n");
+
+	return -ENOTSUP;
+#endif
 }
 
 /**
@@ -327,6 +346,7 @@ static int rsa_init(void)
 
 static int rsa_engine_init(const char *engine_id, ENGINE **pe)
 {
+#ifdef OSSL_ENGINE_SUPPORTED
 	const char *key_pass;
 	ENGINE *e;
 	int ret;
@@ -371,14 +391,22 @@ err_set_rsa:
 err_engine_init:
 	ENGINE_free(e);
 	return ret;
+#else
+	fprintf(stderr, "Engine '%s' isn't available: built without OpenSSL engine support\n",
+		engine_id);
+
+	return -ENOTSUP;
+#endif
 }
 
 static void rsa_engine_remove(ENGINE *e)
 {
+#ifdef OSSL_ENGINE_SUPPORTED
 	if (e) {
 		ENGINE_finish(e);
 		ENGINE_free(e);
 	}
+#endif
 }
 
 static int rsa_sign_with_key(EVP_PKEY *pkey, struct padding_algo *padding_algo,

```
