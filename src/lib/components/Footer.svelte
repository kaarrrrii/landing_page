<script lang="ts">
	type Props = {
		logotype_image?: String;
		text_left1?: String;
		text_left2?: String;
		text_right1?: String;
		text_right2?: String;
		email?: String;
		phone?: String;
	}

	let {
		logotype_image = "src/lib/assets/logotype.svg",
		text_left1 = "TEXT",
		text_left2 = "TEXT",
		text_right1 = "TEXT",
		text_right2 = "TEXT",
		email = "TEXT",
		phone = "TEXT"
	}: Props = $props();
</script>

<section class="footer">
	<section class="logotype">
		<img src={logotype_image} alt="Zenko" class="logo__img">
	</section>
	<section class="footer__links">
		<section class="footer__work__links">
				<section class="footer__left">
					<p>{text_left1}</p>
					<p>{text_left2}</p>
				</section>
				<section class="footer__right">
					<p>{text_right1}</p>
					<p>{text_right2}</p>
				</section>
		</section>
		<section class="footer__contacts">
			<p>{phone}</p>
			<p>{email}</p>
		</section>
	</section>
	<section class="socialNetworks__links">
		<p>ссылки какие-то</p>
	</section>
</section>

<style>
	@import url('https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap');

	* {
		margin: 0;
		padding: 0;
	}

	.footer {
		font-family: "Montserrat", sans-serif;
		font-size: 1.3vw;
		color: #CFCFCF;
		padding: 0px 3vw;
		height: 10vh;
		background-color: #232323;
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.logo__img {
		width: 10vw;
	}

	.footer__links {
		display: flex;
		align-items: center;
	}

	.footer__work__links {
		display: flex;
		justify-content: center;
		margin: 0px 5vw;
	}

	.footer__left, .footer__right, .footer__contacts {
		display: flex;
		flex-direction: column;
		margin-right: 2vw;

	}

	.socialNetworks__links {
		margin-left: 10vw;
	}
</style>